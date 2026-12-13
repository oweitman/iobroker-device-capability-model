# Beispiele zum Geräte- und Capability-Modell

Diese Beispiele veranschaulichen den [Konzeptentwurf](README.md). Sie beschreiben **erwartete Ergebnisse eines vorgeschlagenen Detektors**, nicht das aktuelle Verhalten des ioBroker-Core oder des type-detectors. Objekt-IDs und Hersteller-Namen sind frei gewählt. Die Ergebnisnotation ist ebenfalls illustrativ und noch keine API.

## Annahmen für die Beispiele

Damit die Ergebnisse nachvollziehbar sind, verwenden wir eine Teilmenge des [beispielhaften Capability-Katalogs](README.md):

| Channel-Rolle              | Pflichtwerte                                                                                                      | Optionale Werte                                                |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `capability.switch.v1`     | ein beschreibbarer boolescher State mit `role=switch.power`                                                       | keine                                                          |
| `capability.brightness.v1` | ein beschreibbarer numerischer State mit `role=level.dimmer`, `unit=%`, `min=0`, `max=100`                        | keine                                                          |
| `capability.thermostat.v1` | `level.temperature` als beschreibbarer Sollwert und `value.temperature` als nur lesbarer Istwert, jeweils in `°C` | `level.mode.thermostat` als standardisierter Modus             |
| `capability.battery.v1`    | mindestens einer von `value.battery` in `%` oder einem Spannungswert in `V`                                       | der jeweils andere Messwert und `indicator.maintenance.lowbat` |

Die Doppelverwendung von `value.battery` im letzten Beispiel illustriert die vereinbarte Zuordnung über Rolle **und** Einheit. Der Beispielkatalog erlaubt für die Spannung alternativ `value.voltage`; welche Variante künftig freigegeben wird, ist offen. Die Rollen und Pflichten dieser Tabelle sind keine bereits freigegebenen Standards.

Für die Legacy-Beispiele nehmen wir vereinfachte Muster an: `switch.power` kann als Schaltfähigkeit erkannt werden, `level.dimmer` als Helligkeit und `value.temperature` als Temperaturmessung. Im Beispiel zu überlappenden Treffern akzeptieren zwei Legacy-Muster denselben State. Welche Muster der tatsächliche type-detector heute verwendet, ist dafür nicht maßgeblich.

In den Ergebnissen bedeutet `declared` eine vollständig geprüfte Channel-Deklaration und `inferred` einen heuristischen Treffer. `extraStates` sind vorhandene States, die **nicht** zum Vertrag der deklarierten Fähigkeit gehören. `diagnostics` enthält Fehler und Hinweise. Abgeleitete Geräte-IDs wie `derived:legacy.0.A` sind Platzhalter; ihr endgültiges Format ist offen.

## 1. Neues Gerät: Folder, freie Namen und getrennte Funktionen

```text
light.0
└── EG [folder]
    └── lampe_42 [device]
        ├── EIN_AUS [channel; role=capability.switch.v1]
        │   └── Hersteller_ON [state; role=switch.power; type=boolean; read=true; write=true]
        ├── Anzeige [folder]
        │   └── Helligkeit [channel; role=capability.brightness.v1]
        │       └── Werte [folder]
        │           └── RAW_LEVEL [state; role=level.dimmer; type=number; unit=%; min=0; max=100; read=true; write=true]
        └── Diagnose [folder]
            └── Batterie [channel; role=capability.battery.v1]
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
            "channelId": "light.0.EG.lampe_42.EIN_AUS",
            "type": "switch",
            "version": 1,
            "source": "declared",
            "states": { "power": "light.0.EG.lampe_42.EIN_AUS.Hersteller_ON" }
        },
        {
            "channelId": "light.0.EG.lampe_42.Anzeige.Helligkeit",
            "type": "brightness",
            "version": 1,
            "source": "declared",
            "states": {
                "level": "light.0.EG.lampe_42.Anzeige.Helligkeit.Werte.RAW_LEVEL"
            }
        },
        {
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
    ├── heizung [channel; role=capability.thermostat.v1]
    │   ├── SET_POINT [state; role=level.temperature; type=number; unit=°C; read=true; write=true]
    │   └── ACTUAL [state; role=value.temperature; type=number; unit=°C; read=true; write=false]
    └── einschalten [channel; role=capability.switch.v1]
        └── POWER [state; role=switch.power; type=boolean; read=true; write=true]
```

**Erwartetes Ergebnis:** Ein Gerät mit `thermostat` und `switch`. Soll- und Istwert bilden hier gemeinsam die Thermostat-Funktion. Der unabhängige Ein/Aus-Befehl bleibt in einem eigenen Channel. Die Hersteller-Namen `SET_POINT`, `ACTUAL` und `POWER` haben keinen Einfluss auf die Zuordnung.

## 3. Gleichnamige Rollen: eindeutig oder fehlerhaft

Die beiden `value.battery`-States in Beispiel 1 sind nach dem angenommenen Vertrag unterscheidbar. Ein weiterer Prozentwert im **selben** Channel wäre es nicht:

```text
battery.0
└── sensor_1 [device]
    └── akku [channel; role=capability.battery.v1]
        ├── PCT_A [state; role=value.battery; type=number; unit=%; read=true; write=false]
        └── PCT_B [state; role=value.battery; type=number; unit=%; read=true; write=false]
```

**Erwartetes Ergebnis:** `sensor_1` ist als Device vorhanden, aber `akku` liefert **keine deklarierte Batterie-Fähigkeit**. Beide States passen gleich gut auf den Pflichtwert `percent`. Die Diagnose nennt den mehrdeutigen Pflichtwert und beide State-IDs. Der Detektor wählt keinen willkürlich aus und führt für diesen gültig benannten, aber fehlerhaft befüllten Channel keinen Legacy-Fallback aus. Handelt es sich um zwei Akkus, erhält jeder einen eigenen Channel.

## 4. Teilweise umgestellter Adapter

```text
mixed.0
└── steckdose [device]
    ├── power [channel; role=capability.switch.v1]
    │   └── ON [state; role=switch.power; type=boolean; read=true; write=true]
    └── herstellerwerte [channel; keine Capability-Rolle]
        ├── TEMP [state; role=value.temperature; type=number; unit=°C; read=true; write=false]
        └── CODE [state; role=text; type=string; read=true; write=false]
```

**Erwartetes Ergebnis:** `switch` ist `declared`. Für `herstellerwerte` läuft die Legacy-Erkennung. Unter der angenommenen Temperaturregel entsteht zusätzlich `temperature` als `inferred` auf demselben Device. `CODE` bleibt als einzelner zusätzlicher Datenpunkt verfügbar. Ein neuer Adapter kann damit zunächst nur einen Teil seiner Channels deklarieren.

## 5. Fehlerhafte Deklaration und unbekannte Rolle

**Bekannte Rolle, fehlender Pflichtwert:**

```text
bad.0.lampe [device]
└── power [channel; role=capability.switch.v1]
    └── LEVEL [state; role=level.dimmer; type=number; unit=%; read=true; write=true]
```

**Erwartetes Ergebnis:** Kein `declared`-Treffer für `power`; Diagnose `missing mandatory switch.power`. Für diesen Channel wird nicht auf Legacy-Muster gewechselt. `LEVEL` bleibt als State verfügbar.

**Unbekannte oder falsch geschriebene Capability-Rolle:**

```text
bad.0.andere_lampe [device]
└── power [channel; role=capability.swich.v1]
    └── ON [state; role=switch.power; type=boolean; read=true; write=true]
```

**Erwartetes Ergebnis:** Diagnose `unknown capability role capability.swich.v1`. Anschließend darf das Legacy-Muster einen `inferred`-Schalter liefern. Es entsteht kein `declared`-Treffer, auch wenn der State passend aussieht.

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
│   └── verbindung [channel; role=capability.connectivity.v1]
│       └── ONLINE [state; passende Rolle und Metadaten laut künftigem Vertrag]
└── spieler [folder]
    └── wohnzimmer [device]
        └── power [channel; role=capability.switch.v1]
            └── ON [state; role=switch.power; type=boolean; read=true; write=true]
```

**Erwartetes Ergebnis:** Zwei eigenständige Geräte, `media.0.server` und `media.0.spieler.wohnzimmer`. Der Folder `spieler` ist kein Device. Ein Hub-Bezug zwischen den Geräten ist aus dem Pfad allein nicht zuverlässig ableitbar und müsste bei Bedarf gesondert beschrieben werden. `capability.connectivity.v1` ist hier nur ein Platzhalter, da ihre genaue Definition noch offen ist.
