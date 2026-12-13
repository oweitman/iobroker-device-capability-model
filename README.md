# Entwurf: Geräte und Fähigkeiten in ioBroker

Status: Diskussionsentwurf, Stand 13.12.2026. Die Festlegungen unten stammen aus der Konzeptdiskussion. Änderungen am Core, am type-detector und an offiziellen Dokumenten benötigen eine Abstimmung mit den Core-Entwicklern.

## Ziel und Begriffe

Ein **Device** ist eine eigenständige physische oder logische Einheit, etwa ein Sensor, ein Player, ein Hub oder eine abonnierte Datenquelle. Ein Device enthält niemals ein weiteres Device. Hub und Endgerät erhalten jeweils ein eigenes Device-Objekt. Eine Beziehung zwischen ihnen ist bei Bedarf gesondert zu beschreiben; ihre Lage im Objektbaum drückt sie nicht aus.

Ein **Channel** beschreibt genau eine fachlich zusammengehörige Fähigkeit des Devices. Eine Fähigkeit kann mehrere States benötigen, etwa Sollwert, Istwert und Betriebsart eines Thermostats. Unabhängige Funktionen wie Ein/Aus und Helligkeit erhalten getrennte Channels. Ein Channel enthält keinen weiteren Channel.

Ein **State** ist ein einzelner Wert oder Befehl. Seine Objekt-ID und sein Anzeigename dürfen die Bezeichnungen des Herstellers übernehmen. Die Bedeutung ergibt sich aus `common.role` sowie aus Typ, Einheit, Wertebereich und Lese-/Schreibrechten. Ein State gehört strukturell zu genau einem Channel, kann bei der heuristischen Legacy-Erkennung jedoch in mehreren Treffern verwendet werden.

Ein **Folder** ordnet Objekte für Menschen. Er hat keine fachliche Bedeutung und darf zwischen Adapter-Instanz und Device, Device und Channel sowie Channel und State stehen.

## Verbindliche Struktur für neue Deklarationen

```text
adapter.0
├── wohnzimmer [folder]
│   └── player_1 [device]
│       ├── power [channel; common.role = capability.switch.v1]
│       │   └── Hersteller_ON [state; common.role = switch.power]
│       ├── anzeige [folder]
│       │   └── volume [channel; common.role = capability.volume.v1]
│       │       └── LEVEL [state; common.role = level.volume]
│       └── diagnose [folder]
│           └── battery [channel; common.role = capability.battery.v1]
│               ├── PERCENT [state; common.role = value.battery; common.unit = %]
│               └── VOLT [state; common.role = value.voltage; common.unit = V]
└── player_2 [device]
```

Die beispielhaften Capability-Namen und Pflichtwerte sind noch kein verabschiedeter Katalog. Sie zeigen die Form des Modells. Die Rolle des Channels beginnt mit `capability.` und enthält eine Versionsnummer. Dadurch ist sie von bisherigen, unverbindlichen Channel-Rollen unterscheidbar. Die States behalten ihre eigenen Rollen; ein Capability-Channel ist kein zusätzlicher Datenpunkt.

Ein typisierter Channel darf weitere herstellerspezifische oder diagnostische States enthalten. Sie gehören nur dann zur Fähigkeit, wenn die Definition sie vorsieht. Alle anderen erscheinen im Erkennungsergebnis als zusätzliche States. Geräteweite Werte wie Batterie, Erreichbarkeit und Firmware erhalten, sofern vorhanden, eigene passende Channels. Ein `info`-Channel ist nicht vorgeschrieben.

## Definition einer Fähigkeit

Für jede `capability.<name>.v<N>` legt ein zentral verwalteter Katalog fest:

- die fachliche Bedeutung und Grenze der Fähigkeit;
- Pflichtwerte und optionale Werte, jeweils anhand von State-Rolle, Datentyp, `common.read`, `common.write`, Einheit, Wertebereich und gegebenenfalls `common.states`;
- die erlaubte Anzahl je Wert und die Regel, nach der mehrere States mit derselben Rolle unterschieden werden;
- die Bedeutung der Werte, einschließlich Richtungen, Vorzeichen und Sonderwerten;
- Beispiele für gültige und ungültige Zuordnungen.

Zehn ausgearbeitete Kandidaten mit State-Rollen, Pflichtwerten, Werteverträgen und Beispiel-Objektbäumen stehen im [beispielhaften Capability-Katalog](<Beispielhafter Capability-Katalog.md>).

State-Namen und Objektpfade sind keine Zuordnungskriterien einer deklarierten Fähigkeit. Gleichnamige Rollen in einem Channel sind zulässig, wenn die übrigen Metadaten die vorgesehenen Werte eindeutig unterscheiden. Bleiben zwei States für denselben Wert gleichwertig, ist die Deklaration nicht eindeutig; der Adapter muss sie in getrennte Channels legen oder das Modell muss erweitert werden.

Der Adapter wandelt Herstellerformate für deklarierte Fähigkeiten in die im Katalog festgelegten Typen und Werte um. Fehlt im Katalog ein benötigter Wert, wird zuerst die Definition der Fähigkeit geprüft und gegebenenfalls versioniert erweitert. Neue State-Rollen können begründet in den Rollenkatalog aufgenommen werden. Ein neuer Pflichtwert erfordert eine neue Capability-Version; bestehende Versionen behalten ihre Bedeutung.

## Erkennung

Das Modell beschreibt zunächst einen dynamischen Erkennungsvorgang, keine neue persistente Objektart und keine bestimmte Oberfläche. Eine Bibliothek könnte alle Adapter oder einen ausgewählten Teilbereich untersuchen.

1. Bei einem Channel mit gültiger `capability.*.vN`-Rolle werden alle Pflichtwerte streng geprüft. Nur bei vollständiger, eindeutiger Übereinstimmung entsteht eine deklarierte Fähigkeit. Fehlende, mehrdeutige oder falsch typisierte Pflichtwerte werden als Fehler gemeldet. Zusätzliche States werden gesondert aufgeführt.
2. Bei fehlender Capability-Rolle werden vorhandene Muster zur Legacy-Erkennung angewendet. Das gilt auch für untypisierte Channels in einem sonst teilweise umgestellten Adapter.
3. Bei unbekannter oder fehlerhafter Capability-Rolle wird der Fehler gemeldet und anschließend Legacy-Erkennung versucht. Ein solcher Treffer wird niemals als bestätigte Deklaration ausgegeben.
4. Bei Legacy-Adaptern dürfen `device` und `channel` gleichermaßen mögliche Gerätegrenzen sein. Das gilt auch für bisherige Objektbäume mit States direkt unter Devices, nur Channels, ungewöhnlicher Verschachtelung oder ohne Device-Objekt. Der Detektor darf Geräte zur Laufzeit ableiten.
5. Legacy-Muster dürfen States benachbarter Channels zusammenfassen, wenn ein gemeinsames Device-Objekt oder ein eindeutiges Muster die Zusammengehörigkeit stützt. Alle passenden Treffer werden ausgegeben, auch wenn sie sich überschneiden oder States mehrfach verwenden.
6. Ohne passenden Treffer bleiben die States einzeln nutzbar. Fehlzuordnungen der Heuristik sind möglich; sie können durch Anpassung des Adapters behoben werden. Konsumenten müssen heuristische Treffer von deklarierten Fähigkeiten unterscheiden können.

Ein Erkennungsergebnis sollte mindestens Geräte-ID oder abgeleitete Identität, Channel-ID, Capability-Typ und Version, zugeordnete State-IDs mit ihrer Funktion, zusätzliche States, Herkunft (`declared` oder `inferred`) und Diagnosen enthalten. Bei Legacy-Treffern muss sichtbar sein, welche Objekte und States zum Treffer geführt haben. Eine konkrete API und ein stabiles Format sind Gegenstand der Core-Abstimmung.

## Vorgehen für Adapterentwickler

| Fall                                           | Vorgehen                                                                                                                                                                                       | Datenpunktstruktur und erwartetes Ergebnis                                                                                                                                                                                             |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Neue eigenständige Einheit                     | Ein eigenes `device`-Objekt anlegen. Folder dürfen es einordnen; ein Hub erhält ein getrenntes Device.                                                                                         | [Hub und Endgerät](Beispiele.md#9-hub-und-endgerät)                                                                                                                                                                                    |
| Unterstützte standardisierte Funktion          | Einen Channel unter dem Device anlegen und dessen `common.role` auf eine freigegebene `capability.<name>.vN` setzen. Alle Pflichtwerte mit korrekten State-Rollen und Metadaten bereitstellen. | [Deklarierte Lampe](Beispiele.md#1-neues-gerät-folder-freie-namen-und-getrennte-funktionen)                                                                                                                                            |
| Weitere unabhängige Funktion                   | Einen weiteren Channel anlegen. Ein/Aus und Helligkeit sind getrennt; Sollwert, Istwert und Modus können gemeinsam einen Thermostat-Channel bilden, wenn der Katalog das definiert.            | [Lampe](Beispiele.md#1-neues-gerät-folder-freie-namen-und-getrennte-funktionen), [Thermostat](Beispiele.md#2-zusammengehörige-werte-in-einem-channel)                                                                                  |
| Herstellerdaten ohne passende Fähigkeit        | States in einem untypisierten Channel belassen. Sie bleiben einzeln nutzbar und können heuristisch erkannt werden. Bei allgemein benötigter Funktion eine Katalogerweiterung vorschlagen.      | [Teilweise umgestellter Adapter](Beispiele.md#4-teilweise-umgestellter-adapter)                                                                                                                                                        |
| Zusätzlicher Wert in einem typisierten Channel | Den State dort belassen, wenn das fachlich sinnvoll ist. Der Wert wird getrennt von der deklarierten Fähigkeit ausgegeben, solange ihn deren Definition nicht enthält.                         | [HerstellerCode](Beispiele.md#1-neues-gerät-folder-freie-namen-und-getrennte-funktionen)                                                                                                                                               |
| Zwei States mit derselben Rolle                | Die übrigen Vertragsmerkmale prüfen. Sind beide für denselben Pflichtwert gleichwertig, getrennte Channels nutzen oder die Definition erweitern lassen.                                        | [Eindeutig und mehrdeutig](Beispiele.md#3-gleichnamige-rollen-eindeutig-oder-fehlerhaft)                                                                                                                                               |
| Bekannte, aber unvollständige Capability-Rolle | Fehler melden und keine deklarierte Fähigkeit ausgeben; für diesen Channel keinen Legacy-Fallback ausführen.                                                                                   | [Fehlender Pflichtwert](Beispiele.md#5-fehlerhafte-deklaration-und-unbekannte-rolle)                                                                                                                                                   |
| Unbekannte oder fehlerhafte Capability-Rolle   | Fehler melden und Legacy-Muster versuchen; deren Treffer nur als abgeleitet ausgeben.                                                                                                          | [Schreibfehler in der Rolle](Beispiele.md#5-fehlerhafte-deklaration-und-unbekannte-rolle)                                                                                                                                              |
| Bestehender Adapter ohne Umstellung            | Die bisherigen Objekte und Rollen beibehalten. Die Bibliothek versucht Mustererkennung und kennzeichnet Ergebnisse als abgeleitet.                                                             | [Ungewöhnliche Hierarchie](Beispiele.md#6-legacy-strukturen-ohne-gültige-device-channel-hierarchie), [Überlappungen](Beispiele.md#7-benachbarte-legacy-channels-und-überlappende-treffer), [kein Treffer](Beispiele.md#8-kein-treffer) |

Die vorgeschlagenen Channel-Rollennamen dürfen erst nach Freigabe des Katalogs als verbindliche Schnittstelle verwendet werden. Bis dahin zeigen die Entwürfe das Schema und die Entscheidungspunkte, nicht eine bereits veröffentlichte Implementierung.

## Verhältnis zu bestehender Dokumentation

Die bisherigen State-Rollen bleiben für alte Adapter und Konsumenten gültig. Die bisherigen Gerätemuster des type-detectors bleiben zunächst als Legacy-Erkennung bestehen. Langfristig könnten diese Muster entfallen, falls neue Deklarationen ausreichend verbreitet sind und die Core-Entwickler zustimmen. Das ist keine Löschung bestehender State-Rollen oder Adapter-Objekte.

`common.role` am Channel wird hier vorläufig für Capability-Typ und Version genutzt. Vorteil: kein neues Feld, eindeutig durch den reservierten Präfix. Nachteil: Das Feld erhält je Objekttyp verschiedene Bedeutungen, und bestehende Channel-Rollen müssen sauber als Legacy behandelt werden. Ein separates `common.capability` würde die Bedeutungen klar trennen, benötigt aber eine neue Schemaeigenschaft, Migrationsregeln und eine Abstimmung mit dem Core. Diese Alternative bleibt im Vorschlag für die Core-Entwickler ausdrücklich dokumentiert.

## Noch mit Core-Entwicklern zu klären

- Eigentümerschaft, Versionierung und Freigabeprozess des Capability-Katalogs und neuer State-Rollen.
- Genaue Namen und Pflichtwerte der ersten Fähigkeiten; Aufteilung heutiger type-detector-Gerätetypen in fachliche Channels.
- Ort und API der Erkennungsbibliothek sowie Format und Stabilität abgeleiteter Geräte-IDs.
- Umgang mit großen dynamischen Listen: Eintragschema, stabile Eintrags-IDs, Aktualisierung und Größenbegrenzung statt einer pauschalen JSON-Regel.
- Ob und wie Hub-Beziehungen außerhalb des Objektpfads beschrieben werden.
- Spätere Ablösung der Legacy-Muster und mögliche Unterstützung eines separaten `common.capability`-Felds.
