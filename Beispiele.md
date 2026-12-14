# Beispiele zum Geräte- und Capability-Modell

Diese Beispiele veranschaulichen den [Konzeptentwurf](README.md). Sie beschreiben **erwartete Ergebnisse eines vorgeschlagenen Detektors**, nicht das aktuelle Verhalten des ioBroker-Core oder des type-detectors. Objekt-IDs und Hersteller-Namen sind frei gewählt. Die Ergebnisnotation ist ebenfalls illustrativ und noch keine API. In den Bäumen steht `capability=` verkürzt für `common.capability=` und `role=` für `common.role=`.

## Annahmen für die Beispiele

Damit die Ergebnisse nachvollziehbar sind, verwenden wir eine Teilmenge des [beispielhaften Capability-Katalogs](<Beispielhafter Capability-Katalog.md>). Die konkreten Verträge und weitere Fähigkeiten stehen im [vollständigen Capability-Katalog-Vorschlag](Capability-Katalog-Vorschlag.md):

| `common.capability`-Wert | Pflichtwerte                                                                                                      | Optionale Werte                                                |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `capability.switch.v1`     | ein les- und schreibbarer boolescher State mit `role=switch`, `switch.light` oder `switch.power` | `sensor.switch` oder `sensor.light` als Rückmeldung |
| `capability.brightness.v1` | ein les- und schreibbarer numerischer State mit `role=level.dimmer`, `unit=%`, Wertebereich 0–100 | `value.dimmer` als Istwert |
| `capability.thermostat.v1` | `level.temperature` oder mindestens einer der Sollwerte `level.temperature.heating` und `level.temperature.cooling`, jeweils in `°C` | `value.temperature` als Istwert, `level.mode.thermostat` als Modus |
| `capability.battery.v1`    | mindestens einer von `value.battery` in `%` oder einem Spannungswert in `V`                                       | der jeweils andere Messwert und `indicator.maintenance.lowbat` |

Die Doppelverwendung von `value.battery` im letzten Beispiel illustriert die vereinbarte Zuordnung über Rolle **und** Einheit. Der Beispielkatalog erlaubt für die Spannung alternativ `value.voltage`; welche Variante künftig freigegeben wird, ist offen. Die Rollen und Pflichten dieser Tabelle sind keine bereits freigegebenen Standards.

Für die Legacy-Beispiele nehmen wir vereinfachte Muster an: `switch.power` kann als Schaltfähigkeit erkannt werden, `level.dimmer` als Helligkeit, `value.temperature` als Temperaturmessung und `sensor.motion` als Bewegung. Im Beispiel zu überlappenden Treffern akzeptieren zwei Legacy-Muster denselben State. Welche Muster der tatsächliche type-detector heute verwendet, ist dafür nicht maßgeblich.

In den Ergebnissen bedeutet `declared` eine vollständig geprüfte Deklaration auf Channel oder State und `inferred` einen heuristischen Treffer. `extraStates` sind vorhandene States, die **nicht** zum Vertrag der deklarierten Fähigkeit gehören. `diagnostics` enthält Fehler und Hinweise. Abgeleitete Geräte-IDs wie `derived:legacy.0.A` sind Platzhalter; ihr endgültiges Format ist offen. Eine `channelId` gibt es nur, wenn der Channel selbst die Fähigkeit deklariert. `declarationIds` nennt die deklarierenden Channel- oder State-Objekte.

## 1. Neues Gerät: Folder, freie Namen und getrennte Funktionen

```text
light.0
└── EG [folder]
    └── lampe_42 [device]
        ├── EIN_AUS [channel; capability=capability.switch.v1]
        │   └── Hersteller_ON [state; role=switch.power; type=boolean; read=true; write=true]
        ├── Anzeige [folder]
        │   └── Helligkeit [channel; capability=capability.brightness.v1]
        │       └── Werte [folder]
        │           └── RAW_LEVEL [state; role=level.dimmer; type=number; unit=%; min=0; max=100; read=true; write=true]
        └── Diagnose [folder]
            └── Batterie [channel; capability=capability.battery.v1]
                ├── AkkuPct [state; role=value.battery; type=number; unit=%; read=true; write=false]
                ├── AkkuVolt [state; role=value.battery; type=number; unit=V; read=true; write=false]
                └── HerstellerCode [state; role=text; type=string; read=true; write=false]
```

**Erwartetes Ergebnis:** Ein Gerät `light.0.EG.lampe_42` mit drei deklarierten Fähigkeiten. `switch.power` gehört zu `switch`, `level.dimmer` zu `brightness`; die beiden gleichnamigen Batterierollen werden über `%` und `V` den Feldern `percent` und `voltage` zugeordnet. `HerstellerCode` erscheint nur unter `extraStates` der Batterie-Fähigkeit. Die Folder erzeugen weder weitere Geräte noch Fähigkeiten.

```json
{
    "deviceId": "light.0.EG.lampe_42",
    "capabilities": [
        {
            "declarationIds": ["light.0.EG.lampe_42.EIN_AUS"],
            "channelId": "light.0.EG.lampe_42.EIN_AUS",
            "type": "switch",
            "version": 1,
            "source": "declared",
            "states": { "set": "light.0.EG.lampe_42.EIN_AUS.Hersteller_ON" }
        },
        {
            "declarationIds": ["light.0.EG.lampe_42.Anzeige.Helligkeit"],
            "channelId": "light.0.EG.lampe_42.Anzeige.Helligkeit",
            "type": "brightness",
            "version": 1,
            "source": "declared",
            "states": {
                "set": "light.0.EG.lampe_42.Anzeige.Helligkeit.Werte.RAW_LEVEL"
            }
        },
        {
            "declarationIds": ["light.0.EG.lampe_42.Diagnose.Batterie"],
            "channelId": "light.0.EG.lampe_42.Diagnose.Batterie",
            "type": "battery",
            "version": 1,
            "source": "declared",
            "states": {
                "percent": "light.0.EG.lampe_42.Diagnose.Batterie.AkkuPct",
                "voltage": "light.0.EG.lampe_42.Diagnose.Batterie.AkkuVolt"
            },
            "extraStates": [
                "light.0.EG.lampe_42.Diagnose.Batterie.HerstellerCode"
            ]
        }
    ]
}
```

## 2. Zusammengehörige Werte in einem Channel

```text
climate.0
└── wohnzimmer [device]
    ├── heizung [channel; capability=capability.thermostat.v1]
    │   ├── SET_POINT [state; role=level.temperature; type=number; unit=°C; read=true; write=true]
    │   └── ACTUAL [state; role=value.temperature; type=number; unit=°C; read=true; write=false]
    └── einschalten [channel; capability=capability.switch.v1]
        └── POWER [state; role=switch.power; type=boolean; read=true; write=true]
```

**Erwartetes Ergebnis:** Ein Gerät mit `thermostat` und `switch`. Soll- und Istwert bilden hier gemeinsam die Thermostat-Funktion. Der unabhängige Ein/Aus-Befehl bleibt in einem eigenen Channel. Die Hersteller-Namen `SET_POINT`, `ACTUAL` und `POWER` haben keinen Einfluss auf die Zuordnung.

## 3. Gleichnamige Rollen: eindeutig oder fehlerhaft

Die beiden `value.battery`-States in Beispiel 1 sind nach dem angenommenen Vertrag unterscheidbar. Ein weiterer Prozentwert im **selben** Channel wäre es nicht:

```text
battery.0
└── sensor_1 [device]
    └── akku [channel; capability=capability.battery.v1]
        ├── PCT_A [state; role=value.battery; type=number; unit=%; read=true; write=false]
        └── PCT_B [state; role=value.battery; type=number; unit=%; read=true; write=false]
```

**Erwartetes Ergebnis:** `sensor_1` ist als Device vorhanden, aber `akku` liefert **keine deklarierte Batterie-Fähigkeit**. Beide States passen gleich gut auf den Pflichtwert `percent`. Die Diagnose nennt den mehrdeutigen Pflichtwert und beide State-IDs. Der Detektor wählt keinen willkürlich aus und führt für diesen gültig benannten, aber fehlerhaft befüllten Channel keinen Legacy-Fallback aus. Handelt es sich um zwei Akkus, erhält jeder einen eigenen Channel.

## 4. Teilweise umgestellter Adapter ohne Pfadänderung

```text
mixed.0
└── steckdose [device]
    ├── power [channel; capability=capability.switch.v1]
    │   └── ON [state; role=switch.power; type=boolean; read=true; write=true]
    └── herstellerwerte [channel; kein common.capability]
        ├── TEMP [state; capability=capability.temperature.v1; role=value.temperature; type=number; unit=°C; read=true; write=false]
        ├── PIR [state; role=sensor.motion; type=boolean; read=true; write=false]
        └── CODE [state; role=text; type=string; read=true; write=false]
```

**Erwartetes Ergebnis:** `switch` ist über den Channel deklariert, `temperature` direkt über `TEMP`. Für den nicht deklarierten `PIR` kann die Legacy-Erkennung zusätzlich `motion` als `inferred` liefern. `CODE` bleibt als einzelner Datenpunkt verfügbar. Kein Objektpfad ändert sich; Skripte und Aliase auf `mixed.0.steckdose.herstellerwerte.TEMP` funktionieren weiter.

## 5. Fehlerhafte Deklaration und unbekannte Rolle

**Bekannte Capability, fehlender Pflichtwert:**

```text
bad.0.lampe [device]
└── power [channel; capability=capability.switch.v1]
    └── LEVEL [state; role=level.dimmer; type=number; unit=%; read=true; write=true]
```

**Erwartetes Ergebnis:** Kein `declared`-Treffer für `power`; die Diagnose meldet einen fehlenden Schalt-State, da keine der Rollen `switch`, `switch.light` oder `switch.power` vorhanden ist. Für diesen Channel wird nicht auf Legacy-Muster gewechselt. `LEVEL` bleibt als State verfügbar.

**Unbekannte oder falsch geschriebene Capability-Kennung:**

```text
bad.0.andere_lampe [device]
└── power [channel; capability=capability.swich.v1]
    └── ON [state; role=switch.power; type=boolean; read=true; write=true]
```

**Erwartetes Ergebnis:** Diagnose `unknown capability capability.swich.v1`. Anschließend darf das Legacy-Muster einen `inferred`-Schalter liefern. Es entsteht kein `declared`-Treffer, auch wenn der State passend aussieht.

## 6. Legacy-Strukturen ohne gültige Device-Channel-Hierarchie

```text
legacy.0
├── A [device]
│   ├── ON [state; role=switch.power; type=boolean; write=true]
│   └── LEVEL [state; role=level.dimmer; type=number; unit=%; write=true]
└── B [channel]
    └── TEMP [state; role=value.temperature; type=number; unit=°C; write=false]
```

**Erwartetes Ergebnis:** Der Detektor kann das vorhandene Device-Objekt `A` als Gerät mit heuristisch erkanntem Schalter und Helligkeitswert verwenden. Aus `B` kann er ein weiteres Gerät mit Temperaturmessung ableiten, obwohl `B` nur als Channel angelegt wurde. Für die Legacy-Erkennung sind `device` und `channel` mögliche Gerätegrenzen. Alle **Fähigkeiten** sind `inferred`; nur das Gerät aus `B` ist auch als Geräteobjekt abgeleitet. Das Ergebnis behauptet keine gültige neue Struktur.

## 7. Benachbarte Legacy-Channels und überlappende Treffer

```text
legacy.1
└── lampe [device]
    ├── control [channel]
    │   └── ON [state; role=switch.power; type=boolean; write=true]
    └── dimming [channel]
        └── LEVEL [state; role=level.dimmer; type=number; unit=%; write=true]
```

**Erwartetes Ergebnis:** Beide Channels können unter `lampe` zu einem abgeleiteten Gerät zusammengeführt werden. Angenommen, die Legacy-Muster `light` und `switch` akzeptieren beide den State `ON`: **Beide Treffer werden ausgegeben**, auch wenn sie denselben State verwenden. Ein dritter Treffer `brightness` kann `LEVEL` verwenden. Der Detektor verwirft keine Überschneidung stillschweigend.

```json
{
    "deviceId": "legacy.1.lampe",
    "source": "inferred",
    "matches": [
        {
            "pattern": "light",
            "stateIds": [
                "legacy.1.lampe.control.ON",
                "legacy.1.lampe.dimming.LEVEL"
            ]
        },
        { "pattern": "switch", "stateIds": ["legacy.1.lampe.control.ON"] },
        {
            "pattern": "brightness",
            "stateIds": ["legacy.1.lampe.dimming.LEVEL"]
        }
    ]
}
```

Die Musternamen in diesem Beispiel sind illustrativ. Mehrdeutige Legacy-Ergebnisse sind zulässig und müssen in der Herkunft erkennbar bleiben.

## 8. Kein Treffer

```text
legacy.2
└── rohwerte [channel]
    └── X17 [state; role=state; type=string; read=true; write=false]
```

**Erwartetes Ergebnis:** Keine erkannte Fähigkeit. `legacy.2.rohwerte.X17` bleibt als einzelner Datenpunkt nutzbar und kann weiterhin direkt einer Visualisierung zugeordnet werden. Der Detektor erfindet keine Funktion aus einem bloßen Namen oder einem allgemeinen `state`-Rollenwert.

## 9. Hub und Endgerät

```text
media.0
├── server [device]
│   └── verbindung [channel; capability=capability.connectivity.v1]
│       └── UNREACH [state; role=indicator.maintenance.unreach; type=boolean; read=true; write=false]
└── spieler [folder]
    └── wohnzimmer [device]
        └── power [channel; capability=capability.switch.v1]
            └── ON [state; role=switch.power; type=boolean; read=true; write=true]
```

**Erwartetes Ergebnis:** Zwei eigenständige Geräte, `media.0.server` mit deklarierter `connectivity.v1` und `media.0.spieler.wohnzimmer` mit deklarierter `switch.v1`. Bei `UNREACH` bedeutet `true` nicht erreichbar. Der Folder `spieler` ist kein Device. Ein Hub-Bezug zwischen den Geräten ist aus dem Pfad allein nicht zuverlässig ableitbar und müsste bei Bedarf gesondert beschrieben werden.

## 10. Fähigkeit direkt am State eines unveränderten Legacy-Baums

```text
legacy.3
└── STECKDOSE_ABC [channel; kein common.capability]
    └── POWER [state; capability=capability.switch.v1; role=switch.power; type=boolean; read=true; write=true]
```

**Erwartetes Ergebnis:** Der vorhandene State `legacy.3.STECKDOSE_ABC.POWER` deklariert `switch.v1` selbst. Der Channel dient nur als bisheriger Container; er ist keine notwendige Capability-Grenze. Da kein Device-Objekt existiert, wird das Gerät zur Laufzeit aus dem Legacy-Baum abgeleitet. Die State-ID bleibt identisch und vorhandene Skripte oder Alias-Definitionen müssen nicht geändert werden.

```json
{
    "deviceId": "derived:legacy.3.STECKDOSE_ABC",
    "capabilities": [
        {
            "declarationIds": ["legacy.3.STECKDOSE_ABC.POWER"],
            "type": "switch",
            "version": 1,
            "source": "declared",
            "states": { "set": "legacy.3.STECKDOSE_ABC.POWER" }
        }
    ]
}
```

## 11. Mehrteilige Fähigkeit ohne Channel

```text
climate.1
└── wohnzimmer [device]
    ├── SET_POINT [state; capability=capability.thermostat.v1; role=level.temperature; type=number; unit=°C; read=true; write=true]
    └── ACTUAL [state; capability=capability.thermostat.v1; role=value.temperature; type=number; unit=°C; read=true; write=false]
```

**Erwartetes Ergebnis:** Beide States liegen im selben Device und tragen denselben vollständigen `common.capability`-Wert. Der Beispielvertrag ordnet `SET_POINT` über `level.temperature` und Schreibrecht dem Feld `target` zu und `ACTUAL` über `value.temperature` und fehlendes Schreibrecht dem Feld `actual`. Es entsteht **eine** deklarierte Thermostat-Fähigkeit ohne `channelId`. Die State-Namen spielen für die Zuordnung keine Rolle.

Dasselbe Ergebnis entsteht, wenn die beiden States bereits in unterschiedlichen, **nicht deklarierenden** Legacy-Channels unter `wohnzimmer` liegen. Für diese Deklarationsform zählen Device-Grenze, Capability-Kennung und State-Metadaten; die bisherigen Zwischenpfade bleiben erhalten.

```json
{
    "deviceId": "climate.1.wohnzimmer",
    "capabilities": [
        {
            "declarationIds": [
                "climate.1.wohnzimmer.SET_POINT",
                "climate.1.wohnzimmer.ACTUAL"
            ],
            "type": "thermostat",
            "version": 1,
            "source": "declared",
            "states": {
                "target": "climate.1.wohnzimmer.SET_POINT",
                "actual": "climate.1.wohnzimmer.ACTUAL"
            }
        }
    ]
}
```

Wären im selben Device zwei gleichwertige `SET_POINT`-States mit dieser Capability vorhanden, wäre `target` mehrdeutig. Folder-Namen lösen das nicht; getrennte deklarierende Channels könnten zwei Thermostate eindeutig abgrenzen.

## 12. Channel hat Vorrang vor abweichender State-Angabe

```text
light.1.lampe [device]
└── power [channel; capability=capability.switch.v1]
    └── ON [state; capability=capability.brightness.v1; role=switch.power; type=boolean; read=true; write=true]
```

**Erwartetes Ergebnis:** Der Channel deklariert `switch.v1`. Der State `ON` erfüllt dessen Pflichtwert `set`, obwohl seine eigene Capability-Angabe abweicht. Es entsteht **nur** `switch.v1`; `brightness.v1` wird für diesen State ignoriert. Eine Diagnose nennt den Konflikt und beide Werte. Der Channel-Vorrang gilt auch dann, wenn die State-Angabe syntaktisch gültig ist.

```json
{
    "deviceId": "light.1.lampe",
    "capabilities": [
        {
            "declarationIds": ["light.1.lampe.power"],
            "channelId": "light.1.lampe.power",
            "type": "switch",
            "version": 1,
            "source": "declared",
            "states": { "set": "light.1.lampe.power.ON" },
            "diagnostics": [
                {
                    "stateId": "light.1.lampe.power.ON",
                    "code": "CAPABILITY_CONFLICT",
                    "channelValue": "capability.switch.v1",
                    "stateValue": "capability.brightness.v1"
                }
            ]
        }
    ]
}
```
