# Entwurf: Geräte und Fähigkeiten in ioBroker

Status: Diskussionsentwurf, Stand 13.12.2026. Die Festlegungen unten stammen aus der Konzeptdiskussion. Änderungen am Core, am type-detector und an offiziellen Dokumenten benötigen eine Abstimmung mit den Core-Entwicklern.

## Ziel und Begriffe

Ein **Device** ist eine eigenständige physische oder logische Einheit, etwa ein Sensor, ein Player, ein Hub oder eine abonnierte Datenquelle. Ein Device enthält niemals ein weiteres Device. Hub und Endgerät erhalten jeweils ein eigenes Device-Objekt. Eine Beziehung zwischen ihnen ist bei Bedarf gesondert zu beschreiben; ihre Lage im Objektbaum drückt sie nicht aus.

Ein **Channel** kann eine fachlich zusammengehörige Fähigkeit des Devices bündeln, ist dafür aber **optional**. Eine Fähigkeit kann mehrere States benötigen, etwa Sollwert, Istwert und Betriebsart eines Thermostats. Unabhängige Funktionen wie Ein/Aus und Helligkeit bleiben getrennte Fähigkeiten. Ein Channel enthält keinen weiteren Channel. Ein vorhandener Objektbaum muss zum Ergänzen von Capability-Informationen nicht umgebaut werden.

Ein **State** ist ein einzelner Wert oder Befehl. Seine Objekt-ID und sein Anzeigename dürfen die Bezeichnungen des Herstellers übernehmen. Die Bedeutung ergibt sich aus `common.role` sowie aus Typ, Einheit, Wertebereich und Lese-/Schreibrechten. Ohne Capability-Deklaration auf einem übergeordneten Channel darf ein State die Fähigkeitsinformation selbst in `common.capability` tragen. Auch ein State ohne Channel kann so ausdrücklich einer Fähigkeit zugeordnet werden. Bei der heuristischen Legacy-Erkennung kann ein State in mehreren Treffern verwendet werden.

Ein **Folder** ordnet Objekte für Menschen. Er hat keine fachliche Bedeutung und darf zwischen Adapter-Instanz und Device, Device und Channel, Channel und State sowie Device und einem direkt darunterliegenden State stehen.

## Deklaration ohne Änderung des Objektbaums

```text
adapter.0
├── wohnzimmer [folder]
│   └── player_1 [device]
│       ├── power [channel; common.capability = capability.switch.v1]
│       │   └── Hersteller_ON [state; common.role = switch.power]
│       ├── anzeige [folder]
│       │   └── LEVEL [state; common.role = level.volume; common.capability = capability.volume.v1]
│       └── diagnose [folder]
│           └── battery [channel; common.capability = capability.battery.v1]
│               ├── PERCENT [state; common.role = value.battery; common.unit = %]
│               └── VOLT [state; common.role = value.voltage; common.unit = V]
└── player_2 [device]
```

Die beispielhaften Capability-Namen und Pflichtwerte sind noch kein verabschiedeter Katalog. Sie zeigen beide Deklarationsformen: Der Channel `power` bündelt seine States; `LEVEL` deklariert die eigene Fähigkeit direkt. `common.role` behält auf Channel und State seine bisherige Bedeutung. Nur `common.capability` beschreibt die Fähigkeit und ihre Version. Der Wert enthält den vollständigen Bezeichner, etwa `capability.switch.v1`. Existieren beide Angaben auf einem Channel und einem darunterliegenden State, hat die Channel-Angabe Vorrang. Ein abweichender State-Wert wird ignoriert und als Diagnose gemeldet.

Ein deklarierter Channel darf weitere herstellerspezifische oder diagnostische States enthalten. Sie gehören nur dann zur Fähigkeit, wenn die Definition sie vorsieht. Alle anderen erscheinen im Erkennungsergebnis als zusätzliche States. Geräteweite Werte wie Batterie, Erreichbarkeit und Firmware können eigene Channels oder direkt deklarierte States erhalten. Ein `info`-Channel ist nicht vorgeschrieben. Bestehende IDs und Pfade bleiben erhalten, sodass darauf bezogene Skripte und Aliase weiter funktionieren.

## Definition einer Fähigkeit

Für jede `capability.<name>.v<N>` legt ein zentral verwalteter Katalog fest:

- die fachliche Bedeutung und Grenze der Fähigkeit;
- Pflichtwerte und optionale Werte, jeweils anhand von State-Rolle, Datentyp, `common.read`, `common.write`, Einheit, Wertebereich und gegebenenfalls `common.states`;
- die erlaubte Anzahl je Wert und die Regel, nach der mehrere States mit derselben Rolle unterschieden werden;
- die Bedeutung der Werte, einschließlich Richtungen, Vorzeichen und Sonderwerten;
- Beispiele für gültige und ungültige Zuordnungen.

Zehn ausgearbeitete Kandidaten mit State-Rollen, Pflichtwerten, Werteverträgen und Beispiel-Objektbäumen stehen im [beispielhaften Capability-Katalog](<Beispielhafter Capability-Katalog.md>).

Der [vollständige Capability-Katalog-Vorschlag](Capability-Katalog-Vorschlag.md) leitet kleinteiligere Fähigkeiten aus allen 52 Gerätetemplates in `DEVICES.md` ab und benennt die offenen Entscheidungen für die Diskussion mit den Core-Entwicklern.

State-Namen und Objektpfade sind keine Zuordnungskriterien einer deklarierten Fähigkeit. Gleichnamige Rollen innerhalb einer Fähigkeit sind zulässig, wenn die übrigen Metadaten die vorgesehenen Werte eindeutig unterscheiden. Bleiben zwei States für denselben Wert gleichwertig, ist die Deklaration nicht eindeutig; der Adapter muss die Fähigkeitsinstanzen trennen oder das Modell erweitern lassen.

**Ohne deklarierenden Channel** werden States desselben Geräts mit identischem `common.capability`-Wert als Kandidaten einer Fähigkeitsinstanz betrachtet. Der Katalog ordnet sie seinen Feldern über `common.role`, Lese-/Schreibrecht, `common.type`, `common.unit` und weitere Vertragsmerkmale zu. Folder und State-Namen gruppieren nicht. Sind mehrere gleiche Fähigkeitsinstanzen innerhalb eines Geräts dadurch nicht eindeutig zu trennen, können getrennte deklarierende Channels die Instanzen abgrenzen. Fehlt ein Device-Objekt, wird die Gerätegrenze wie bei Legacy-Strukturen aus dem vorhandenen Baum abgeleitet; das Ergebnis kennzeichnet diese Ableitung.

Der Adapter wandelt Herstellerformate für deklarierte Fähigkeiten in die im Katalog festgelegten Typen und Werte um. Fehlt im Katalog ein benötigter Wert, wird zuerst die Definition der Fähigkeit geprüft und gegebenenfalls versioniert erweitert. Neue State-Rollen können begründet in den Rollenkatalog aufgenommen werden. Ein neuer Pflichtwert erfordert eine neue Capability-Version; bestehende Versionen behalten ihre Bedeutung.

## Erkennung

Das Modell beschreibt zunächst einen dynamischen Erkennungsvorgang, keine neue persistente Objektart und keine bestimmte Oberfläche. Eine Bibliothek könnte alle Adapter oder einen ausgewählten Teilbereich untersuchen.

1. Für einen State hat `common.capability` eines übergeordneten Channels immer Vorrang vor einer eigenen `common.capability`-Angabe, auch wenn der Channel-Wert später als ungültig erkannt wird. Ein abweichender State-Wert wird ignoriert und als Konflikt diagnostiziert. Ein Channel ohne diese Angabe verhindert eine State-Deklaration nicht.
2. Ohne deklarierenden Channel werden States mit identischem `common.capability`-Wert innerhalb desselben Geräts gruppiert und anhand von Rolle, Zugriffsrechten, Typ und Einheit den Feldern der Fähigkeit zugeordnet.
3. Eine bekannte Capability-Deklaration auf Channel oder State wird anhand aller Pflichtwerte streng geprüft. Nur bei vollständiger, eindeutiger Übereinstimmung entsteht eine deklarierte Fähigkeit. Fehlende, mehrdeutige oder falsch typisierte Pflichtwerte werden als Fehler gemeldet; für diese Deklaration wird nicht auf Mustererkennung gewechselt. Zusätzliche States werden gesondert aufgeführt.
4. Für Objekte ohne anwendbare `common.capability` werden vorhandene Muster zur Legacy-Erkennung angewendet. Das gilt auch in teilweise umgestellten Adaptern.
5. Bei unbekanntem oder fehlerhaftem `common.capability`-Wert wird der Fehler gemeldet und anschließend Legacy-Erkennung versucht. Ein solcher Treffer wird niemals als bestätigte Deklaration ausgegeben.
6. Bei Legacy-Adaptern dürfen `device` und `channel` gleichermaßen mögliche Gerätegrenzen sein. Das gilt auch für bisherige Objektbäume mit States direkt unter Devices, nur Channels, ungewöhnlicher Verschachtelung oder ohne Device-Objekt. Der Detektor darf Geräte zur Laufzeit ableiten.
7. Legacy-Muster dürfen States benachbarter Channels zusammenfassen, wenn ein gemeinsames Device-Objekt oder ein eindeutiges Muster die Zusammengehörigkeit stützt. Alle passenden Treffer werden ausgegeben, auch wenn sie sich überschneiden oder States mehrfach verwenden.
8. Ohne passenden Treffer bleiben die States einzeln nutzbar. Fehlzuordnungen der Heuristik sind möglich; sie können durch Anpassung des Adapters behoben werden. Konsumenten müssen heuristische Treffer von deklarierten Fähigkeiten unterscheiden können.

Ein Erkennungsergebnis sollte mindestens Geräte-ID oder abgeleitete Identität, IDs aller deklarierenden Objekte, optionale Channel-ID, Capability-Typ und Version, zugeordnete State-IDs mit ihrer Funktion, zusätzliche States, Herkunft (`declared` oder `inferred`) und Diagnosen enthalten. Bei Legacy-Treffern muss sichtbar sein, welche Objekte und States zum Treffer geführt haben. Eine konkrete API und ein stabiles Format sind Gegenstand der Core-Abstimmung.

## Vorgehen für Adapterentwickler

| Fall                                           | Vorgehen                                                                                                                                                                                       | Datenpunktstruktur und erwartetes Ergebnis                                                                                                                                                                                             |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Neue eigenständige Einheit                     | Ein eigenes `device`-Objekt anlegen. Folder dürfen es einordnen; ein Hub erhält ein getrenntes Device.                                                                                         | [Hub und Endgerät](Beispiele.md#9-hub-und-endgerät)                                                                                                                                                                                    |
| Unterstützte standardisierte Funktion          | Eine freigegebene Fähigkeit in `common.capability` eines Channels oder States deklarieren. Alle Pflichtwerte mit korrekten State-Rollen und Metadaten bereitstellen. | [Deklarierte Lampe](Beispiele.md#1-neues-gerät-folder-freie-namen-und-getrennte-funktionen)                                                                                                                                            |
| Weitere unabhängige Funktion                   | Eine weitere Fähigkeit deklarieren. Ein/Aus und Helligkeit sind getrennt; Sollwert, Istwert und Modus können gemeinsam eine Thermostat-Fähigkeit bilden, wenn der Katalog das definiert.            | [Lampe](Beispiele.md#1-neues-gerät-folder-freie-namen-und-getrennte-funktionen), [Thermostat mit Channel](Beispiele.md#2-zusammengehörige-werte-in-einem-channel), [ohne Channel](Beispiele.md#11-mehrteilige-fähigkeit-ohne-channel)                                                                                  |
| Herstellerdaten ohne passende Fähigkeit        | States ohne Deklaration belassen. Sie bleiben einzeln nutzbar und können heuristisch erkannt werden. Bei allgemein benötigter Funktion eine Katalogerweiterung vorschlagen.      | [Teilweise umgestellter Adapter](Beispiele.md#4-teilweise-umgestellter-adapter-ohne-pfadänderung)                                                                                                                                                        |
| Zusätzlicher Wert in einem typisierten Channel | Den State dort belassen, wenn das fachlich sinnvoll ist. Der Wert wird getrennt von der deklarierten Fähigkeit ausgegeben, solange ihn deren Definition nicht enthält.                         | [HerstellerCode](Beispiele.md#1-neues-gerät-folder-freie-namen-und-getrennte-funktionen)                                                                                                                                               |
| Zwei States mit derselben Rolle                | Die übrigen Vertragsmerkmale prüfen. Sind beide für denselben Pflichtwert gleichwertig, die Instanzen über getrennte deklarierende Channels abgrenzen oder die Definition erweitern lassen.                                        | [Eindeutig und mehrdeutig](Beispiele.md#3-gleichnamige-rollen-eindeutig-oder-fehlerhaft)                                                                                                                                               |
| Bekannte, aber unvollständige Capability | Fehler melden und keine deklarierte Fähigkeit ausgeben; für diese Deklaration keinen Legacy-Fallback ausführen.                                                                                   | [Fehlender Pflichtwert](Beispiele.md#5-fehlerhafte-deklaration-und-unbekannte-rolle)                                                                                                                                                   |
| Unbekannte oder fehlerhafte Capability   | Fehler melden und Legacy-Muster versuchen; deren Treffer nur als abgeleitet ausgeben.                                                                                                          | [Schreibfehler in der Kennung](Beispiele.md#5-fehlerhafte-deklaration-und-unbekannte-rolle)                                                                                                                                              |
| Bestehender Adapter ohne Umstellung            | Die bisherigen Objekte und Rollen beibehalten. Die Bibliothek versucht Mustererkennung und kennzeichnet Ergebnisse als abgeleitet.                                                             | [Ungewöhnliche Hierarchie](Beispiele.md#6-legacy-strukturen-ohne-gültige-device-channel-hierarchie), [Überlappungen](Beispiele.md#7-benachbarte-legacy-channels-und-überlappende-treffer), [kein Treffer](Beispiele.md#8-kein-treffer) |

Der [State im unveränderten Legacy-Baum](Beispiele.md#10-fähigkeit-direkt-am-state-eines-unveränderten-legacy-baums) zeigt die neue Deklaration ohne Channel und ohne Änderung bestehender Objekt-IDs. [Zwei Thermostat-States ohne Channel](Beispiele.md#11-mehrteilige-fähigkeit-ohne-channel) zeigen die Gruppierung nach Capability und State-Metadaten. Das [Konfliktbeispiel](Beispiele.md#12-channel-hat-vorrang-vor-abweichender-state-angabe) zeigt den Channel-Vorrang samt Diagnose. Die vorgeschlagenen Capability-Kennungen dürfen erst nach Freigabe des Katalogs als verbindliche Schnittstelle verwendet werden. Bis dahin zeigen die Entwürfe das Schema und die Entscheidungspunkte, nicht eine bereits veröffentlichte Implementierung.

## Verhältnis zu bestehender Dokumentation

Die bisherigen State-Rollen bleiben für alte Adapter und Konsumenten gültig. Die bisherigen Gerätemuster des type-detectors bleiben zunächst als Legacy-Erkennung bestehen. Langfristig könnten diese Muster entfallen, falls neue Deklarationen ausreichend verbreitet sind und die Core-Entwickler zustimmen. Das ist keine Löschung bestehender State-Rollen oder Adapter-Objekte.

Die Fähigkeitsinformation steht ausschließlich im optionalen String-Feld `common.capability`, unabhängig davon, ob ein Channel oder State sie trägt. Der Wert ist der vollständige versionierte Bezeichner wie `capability.thermostat.v1`. `common.role` behält auf beiden Objekttypen seine bisherige Bedeutung. Vorhandene Adapter können die neue Metadaten-Eigenschaft ergänzen, ohne IDs oder Objektpfade zu verändern. Die Einführung des Feldes benötigt eine Abstimmung mit den Core-Entwicklern; der Entwurf verwendet es bereits als Zielmodell.

## Noch mit Core-Entwicklern zu klären

- Eigentümerschaft, Versionierung und Freigabeprozess des Capability-Katalogs und neuer State-Rollen.
- Genaue Namen und Pflichtwerte der ersten Fähigkeiten; Aufteilung heutiger type-detector-Gerätetypen in fachliche Fähigkeiten.
- Ort und API der Erkennungsbibliothek sowie Format und Stabilität abgeleiteter Geräte-IDs.
- Umgang mit großen dynamischen Listen: Eintragschema, stabile Eintrags-IDs, Aktualisierung und Größenbegrenzung statt einer pauschalen JSON-Regel.
- Ob und wie Hub-Beziehungen außerhalb des Objektpfads beschrieben werden.
- Spätere Ablösung der Legacy-Muster und Core-Unterstützung für `common.capability` auf Channels und States.
