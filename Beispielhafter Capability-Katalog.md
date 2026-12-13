# Beispielhafter Capability-Katalog

Status: Diskussionsentwurf, Stand 13.12.2026. Diese zehn Einträge zeigen, wie ein Katalog für [das vorgeschlagene Geräte- und Capability-Modell](README.md) aussehen **könnte**. Sie sind aus häufigen Typen und Rollen der bisherigen [DEVICES-Dokumentation](drafts/DEVICES.md) abgeleitet. Namen, Pflichtwerte und Werteverträge sind noch nicht vom ioBroker-Core freigegeben.

## Leseregeln für die Einträge

- Die Rolle `capability.<name>.v1` steht am **Channel**. Die in den Tabellen genannten Rollen stehen an **States** unter diesem Channel, auch wenn Folder dazwischenliegen.
- **Pflicht** bedeutet: genau ein passender State, sofern beim Eintrag keine Alternative angegeben ist. **Optional** bedeutet: null oder ein passender State. Die Zuordnung verwendet Rolle, Typ, Lese-/Schreibrecht, Einheit und weitere angegebene Metadaten; State-ID und Anzeigename sind frei.
- Ein vorhandener optionaler State muss ebenfalls zum Vertrag passen. Weitere States sind erlaubt, gehören aber nicht zur Capability und werden als `extraStates` ausgegeben.
- `R` steht für `common.read=true`, `W` für `common.write=true`; `–` bedeutet `false`. Herstellerwerte müssen in die festgelegte Darstellung umgewandelt werden. Ein bekannter Channel mit fehlenden oder mehrdeutigen Pflichtwerten liefert keine deklarierte Fähigkeit.
- Die Beispielpfade sind absichtlich kurz. Alle Geräte liegen als eigenständige `device`-Objekte unter einer Adapterinstanz; Folder können auf jeder vereinbarten Strecke eingefügt werden.

## Übersicht und Zerlegung bisheriger Gerätetypen

| Nr. | Vorgeschlagene Channel-Rolle | Aus bisherigen DEVICES-Typen              | Abgrenzung                                                                              |
| --- | ---------------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------- |
| 1   | `capability.switch.v1`       | `light`, `socket`, `dimmer`, `thermostat` | Eigenständige Ein/Aus-Funktion; Helligkeit, Klima und Energie sind andere Channels.     |
| 2   | `capability.brightness.v1`   | `dimmer`, `ct`, `hue`, `rgb`              | Dimmwert und Rückmeldung; Schalten und Farbwahl sind andere Channels.                   |
| 3   | `capability.temperature.v1`  | `temperature`, `airQuality`, `thermostat` | Reine Temperaturmessung; Feuchte und Sollwertregelung sind andere Fähigkeiten.          |
| 4   | `capability.humidity.v1`     | `humidity`, `temperature`, `thermostat`   | Reine Feuchtemessung; Temperatur ist ein anderer Channel.                               |
| 5   | `capability.motion.v1`       | `motion`, `camera`                        | Bewegungsereignis; Beleuchtungsstärke und Batterie sind andere Channels.                |
| 6   | `capability.blind.v1`        | `blinds`, `blindButtons`                  | Position und zugehörige Fahrbefehle einer Beschattung.                                  |
| 7   | `capability.thermostat.v1`   | `thermostat`, `airCondition`              | Zusammengehörige Soll-/Ist-Temperatur und Betriebsart; separates Power bleibt `switch`. |
| 8   | `capability.lock.v1`         | `lock`                                    | Ver- und Entriegeln mit Rückmeldung; Türkontakt ist eine andere Fähigkeit.              |
| 9   | `capability.media_player.v1` | `mediaPlayer`, `tv`                       | Wiedergabestatus und Transport; Lautstärke, Power und Verbindung sind andere Channels.  |
| 10  | `capability.battery.v1`      | optionale Batterie-Zeilen vieler Typen    | Geräteweite Akkuwerte; eigener Channel statt Wiederholung in jeder Funktion.            |

Diese Zerlegung ist eine **Kandidatenentscheidung**. Insbesondere `blind`, `thermostat` und `media_player` sind Beispiele für eine fachlich zusammengehörige Funktion mit mehreren States. Ein nur lesbarer Schaltstatus ohne Steuerbefehl erfüllt `switch.v1` nicht; dafür wäre eine eigene Sensor-Fähigkeit zu definieren oder der State bleibt zunächst zusätzlich beziehungsweise wird legacy erkannt.

## 1. `capability.switch.v1`

**Bedeutung:** Eine unabhängig schaltbare Ein/Aus-Funktion. `true` bedeutet an, `false` aus. Ein Schalter für eine Lampe und ein Schalter für eine Steckdose verwenden dieselbe Fähigkeit; die Art des Devices entsteht nicht aus dem State-Namen.

| Wert     | Pflicht | State-Rolle     | Typ     | R/W | Weitere Regeln                             |
| -------- | ------- | --------------- | ------- | --- | ------------------------------------------ |
| `set`    | ja      | `switch.power`  | boolean | R/W | `true=an`, `false=aus`                     |
| `actual` | nein    | `sensor.switch` | boolean | R/– | Rückmeldung, wenn vom Setzwert verschieden |

```text
plug.0.steckdose [device]
└── power [channel; role=capability.switch.v1]
    ├── POWER_SET [state; role=switch.power; type=boolean; read=true; write=true]
    └── POWER_ACTUAL [state; role=sensor.switch; type=boolean; read=true; write=false]
```

**Ergebnis:** `switch.v1` mit `set → POWER_SET` und `actual → POWER_ACTUAL`. Ein numerischer Herstellerwert `0/1` muss vor der Deklaration in boolean übersetzt werden. Quelle: bisherige [`light`](drafts/DEVICES.md#light-switch-light)- und [`socket`](drafts/DEVICES.md#socket-socket)-Muster.

## 2. `capability.brightness.v1`

**Bedeutung:** Eine einstellbare Helligkeit. Ein/Aus ist eine getrennte Fähigkeit.

| Wert     | Pflicht | State-Rolle    | Typ    | R/W | Weitere Regeln                                         |
| -------- | ------- | -------------- | ------ | --- | ------------------------------------------------------ |
| `set`    | ja      | `level.dimmer` | number | R/W | `%`, `min=0`, `max=100`; `0` ist niedrigste Helligkeit |
| `actual` | nein    | `value.dimmer` | number | R/– | `%`, Wertebereich 0–100                                |

```text
light.0.lampe [device]
└── dimmer [channel; role=capability.brightness.v1]
    ├── LEVEL [state; role=level.dimmer; type=number; unit=%; min=0; max=100; read=true; write=true]
    └── LEVEL_ACTUAL [state; role=value.dimmer; type=number; unit=%; read=true; write=false]
```

**Ergebnis:** `brightness.v1` mit Setzwert und Rückmeldung. Wenn die Lampe separat ein- und ausgeschaltet wird, erhält sie zusätzlich einen `switch`-Channel. Quelle: bisheriges [`dimmer`](drafts/DEVICES.md#light-dimmer-dimmer)-Muster.

## 3. `capability.temperature.v1`

**Bedeutung:** Eine gemessene Temperatur, unabhängig davon, ob dasselbe Device auch Feuchte oder andere Werte liefert.

| Wert     | Pflicht | State-Rolle         | Typ    | R/W | Weitere Regeln                                                   |
| -------- | ------- | ------------------- | ------ | --- | ---------------------------------------------------------------- |
| `actual` | ja      | `value.temperature` | number | R/– | `°C`; eine andere Herstellereinheit wird vom Adapter umgerechnet |

```text
sensor.0.zimmer [device]
└── temperatur [channel; role=capability.temperature.v1]
    └── TEMPERATURE [state; role=value.temperature; type=number; unit=°C; read=true; write=false]
```

**Ergebnis:** Eine Temperatur-Fähigkeit mit `actual → TEMPERATURE`. Zwei unabhängige Messorte am selben Device benötigen zwei Temperatur-Channels, etwa `innen` und `außen`; jeder kann dieselbe State-Rolle nutzen. Quelle: bisheriges [`temperature`](drafts/DEVICES.md#temperature-temperature)-Muster.

## 4. `capability.humidity.v1`

**Bedeutung:** Eine relative Feuchtemessung. Temperaturwerte desselben Sensors gehören in einen separaten Channel.

| Wert     | Pflicht | State-Rolle      | Typ    | R/W | Weitere Regeln              |
| -------- | ------- | ---------------- | ------ | --- | --------------------------- |
| `actual` | ja      | `value.humidity` | number | R/– | `%`, gültiger Bereich 0–100 |

```text
sensor.0.zimmer [device]
└── luftfeuchte [channel; role=capability.humidity.v1]
    └── HUMIDITY [state; role=value.humidity; type=number; unit=%; read=true; write=false]
```

**Ergebnis:** Eine Feuchte-Fähigkeit. Das Device kann parallel `temperature.v1` besitzen, ohne einen gemeinsamen „Klima“-Channel zu benötigen. Quelle: bisheriges [`humidity`](drafts/DEVICES.md#humidity-humidity)-Muster.

## 5. `capability.motion.v1`

**Bedeutung:** Erkennung von Bewegung. `true` bedeutet Bewegung erkannt.

| Wert       | Pflicht | State-Rolle     | Typ     | R/W | Weitere Regeln                          |
| ---------- | ------- | --------------- | ------- | --- | --------------------------------------- |
| `detected` | ja      | `sensor.motion` | boolean | R/– | `true=Bewegung`, `false=keine Bewegung` |

```text
sensor.0.flur [device]
└── bewegung [channel; role=capability.motion.v1]
    └── PIR [state; role=sensor.motion; type=boolean; read=true; write=false]
```

**Ergebnis:** `motion.v1`. Ein gleichzeitig gemessener Lux-Wert ist keine zweite Bewegungsinformation und kann einen eigenen Helligkeitsmess-Channel erhalten; dieser Katalog enthält ihn noch nicht. Quelle: bisheriges [`motion`](drafts/DEVICES.md#motion-sensor-motion)-Muster.

## 6. `capability.blind.v1`

**Bedeutung:** Position und zugehörige Fahrbefehle eines Rollladens oder einer Jalousie. Anders als bei `switch` und `brightness` gehören Setzposition, Istposition und Stopp zum selben Bedienablauf.

| Wert             | Pflicht | State-Rolle         | Typ     | R/W | Weitere Regeln                                            |
| ---------------- | ------- | ------------------- | ------- | --- | --------------------------------------------------------- |
| `positionSet`    | ja      | `level.blind`       | number  | R/W | `%`, `min=0`, `max=100`; `0=geschlossen`, `100=geöffnet`  |
| `positionActual` | nein    | `value.blind`       | number  | R/– | `%`, gleiche Richtung                                     |
| `stop`           | nein    | `button.stop.blind` | boolean | –/W | Auslösekommando; Wertsemantik noch im Katalog festzulegen |
| `tiltSet`        | nein    | `level.tilt`        | number  | R/W | `%`, `0=geschlossen`, `100=geöffnet`                      |

```text
blind.0.fenster [device]
└── behang [channel; role=capability.blind.v1]
    ├── TARGET [state; role=level.blind; type=number; unit=%; min=0; max=100; read=true; write=true]
    ├── POSITION [state; role=value.blind; type=number; unit=%; read=true; write=false]
    └── STOP [state; role=button.stop.blind; type=boolean; read=false; write=true]
```

**Ergebnis:** `blind.v1` mit Zielposition, Istposition und Stopp. Eine nur über Öffnen/Schließen-Tasten steuerbare Beschattung erfüllt diesen Vertrag nicht; dafür wäre eine eigene Fähigkeit wie `blind_buttons.v1` zu definieren. Quelle: bisherige [`blinds`](drafts/DEVICES.md#blinds-or-shutter-blinds)- und [`blindButtons`](drafts/DEVICES.md#blinds-controlled-only-by-buttons-blindbuttons)-Muster.

## 7. `capability.thermostat.v1`

**Bedeutung:** Regelung einer Zieltemperatur mit Istwert. Sollwert und Rückmeldung bilden eine gemeinsame Funktion; Power, Batterie und Feuchte sind andere Fähigkeiten.

| Wert         | Pflicht | State-Rolle             | Typ    | R/W | Weitere Regeln                                                        |
| ------------ | ------- | ----------------------- | ------ | --- | --------------------------------------------------------------------- |
| `target`     | ja      | `level.temperature`     | number | R/W | `°C`; gültiger Gerätespielraum über `min` und `max`                   |
| `actual`     | ja      | `value.temperature`     | number | R/– | `°C`                                                                  |
| `modeSet`    | nein    | `level.mode.thermostat` | string | R/W | `common.states` muss die unterstützten standardisierten Modi benennen |
| `modeActual` | nein    | `value.mode.thermostat` | string | R/– | gleiche Modusnamen, soweit verfügbar                                  |

```text
climate.0.heizkörper [device]
└── regelung [channel; role=capability.thermostat.v1]
    ├── Soll [state; role=level.temperature; type=number; unit=°C; min=5; max=30; read=true; write=true]
    ├── Ist [state; role=value.temperature; type=number; unit=°C; read=true; write=false]
    └── Modus [state; role=level.mode.thermostat; type=string; states=AUTO/MANUAL/VACATION; read=true; write=true]
```

**Ergebnis:** `thermostat.v1` mit Sollwert, Istwert und optionalem Modus. Der bisherige `thermostat`-Typ verlangt nur einen von mehreren Sollwerten und macht den Istwert optional; dieser Beispielvertrag ist bewusst enger. Heiz-/Kühl-Sollwerte wären in einer weiteren Version oder einer eigenen Variante zu klären. Quelle: bisheriges [`thermostat`](drafts/DEVICES.md#thermostat-thermostat)-Muster.

## 8. `capability.lock.v1`

**Bedeutung:** Ver- und Entriegeln. Die Werte folgen der bestehenden `switch.lock`-Semantik: `true=entriegelt`, `false=verriegelt`.

| Wert          | Pflicht | State-Rolle   | Typ     | R/W | Weitere Regeln                        |
| ------------- | ------- | ------------- | ------- | --- | ------------------------------------- |
| `setUnlocked` | ja      | `switch.lock` | boolean | R/W | `true=entriegelt`, `false=verriegelt` |
| `isUnlocked`  | nein    | `sensor.lock` | boolean | R/– | gleiche Bedeutung; Rückmeldung        |

```text
lock.0.haustür [device]
└── schloss [channel; role=capability.lock.v1]
    ├── COMMAND [state; role=switch.lock; type=boolean; read=true; write=true]
    └── STATUS [state; role=sensor.lock; type=boolean; read=true; write=false]
```

**Ergebnis:** `lock.v1` mit Befehl und Rückmeldung. Der Türkontakt `sensor.door` gehört in einen eigenen Channel, weil offen/geschlossen nicht dasselbe wie ver-/entriegelt ist. Quelle: bisheriges [`lock`](drafts/DEVICES.md#lock-lock)-Muster.

## 9. `capability.media_player.v1`

**Bedeutung:** Wiedergabestatus und Transport eines Players. Das bisherige Muster enthält auch Lautstärke, Stummschaltung und Verbindung; im neuen Modell erhalten unabhängig bedienbare Funktionen eigene Channels.

| Wert     | Pflicht | State-Rolle    | Typ     | R/W | Weitere Regeln                                               |
| -------- | ------- | -------------- | ------- | --- | ------------------------------------------------------------ |
| `state`  | ja      | `media.state`  | string  | R/– | genau `play`, `pause` oder `stop`; Herstellerwerte umwandeln |
| `play`   | nein    | `button.play`  | boolean | –/W | Auslösekommando                                              |
| `pause`  | nein    | `button.pause` | boolean | –/W | Auslösekommando                                              |
| `stop`   | nein    | `button.stop`  | boolean | –/W | Auslösekommando                                              |
| `next`   | nein    | `button.next`  | boolean | –/W | Auslösekommando                                              |
| `title`  | nein    | `media.title`  | string  | R/– | aktueller Titel                                              |
| `artist` | nein    | `media.artist` | string  | R/– | aktueller Interpret                                          |

```text
media.0.wohnzimmer [device]
└── wiedergabe [channel; role=capability.media_player.v1]
    ├── PLAYER_STATE [state; role=media.state; type=string; states=play/pause/stop; read=true; write=false]
    ├── PLAY [state; role=button.play; type=boolean; read=false; write=true]
    └── TITLE [state; role=media.title; type=string; read=true; write=false]
```

**Ergebnis:** `media_player.v1` mit Status, Play-Befehl und Titel. Ein Player ohne Transportbefehle erfüllt hier trotzdem den Pflichtwert `state` und ist als nur lesbare Wiedergabefunktion erkennbar. Für `level.volume` und `media.mute` wäre ein separater Volume-Channel zu definieren. Quelle: bisheriges [`mediaPlayer`](drafts/DEVICES.md#media-player-mediaplayer)-Muster.

## 10. `capability.battery.v1`

**Bedeutung:** Gerätezustand des Akkus oder der Batterie. Der Channel gehört zum Device und wird nicht in jeder anderen Funktion wiederholt.

| Wert      | Pflicht                                  | State-Rolle                              | Typ     | R/W | Weitere Regeln                                              |
| --------- | ---------------------------------------- | ---------------------------------------- | ------- | --- | ----------------------------------------------------------- |
| `percent` | mindestens einer aus `percent`/`voltage` | `value.battery`                          | number  | R/– | `%`, Bereich 0–100                                          |
| `voltage` | mindestens einer aus `percent`/`voltage` | `value.voltage` **oder** `value.battery` | number  | R/– | `V`; falls `value.battery`, Unterscheidung über die Einheit |
| `low`     | nein                                     | `indicator.maintenance.lowbat`           | boolean | R/– | `true` bedeutet niedriger Batteriestand                     |

```text
sensor.0.flur [device]
└── akku [channel; role=capability.battery.v1]
    ├── PCT [state; role=value.battery; type=number; unit=%; read=true; write=false]
    ├── VOLT [state; role=value.battery; type=number; unit=V; read=true; write=false]
    └── LOWBAT [state; role=indicator.maintenance.lowbat; type=boolean; read=true; write=false]
```

**Ergebnis:** `battery.v1` mit zwei Messwerten trotz gleicher State-Rolle. Zwei Prozentwerte im selben Channel wären für `percent` mehrdeutig und machten die Deklaration ungültig. Die erlaubte alternative Spannungrolle ist eine bewusst zu prüfende Katalogentscheidung; im bestehenden Rollen-Katalog ist `value.voltage` die spezifischere Spannungsrolle. Quelle: Batterie-Zeilen vieler [DEVICES-Typen](drafts/DEVICES.md#devices) und das [Beispiel zu doppelten Rollen](Beispiele.md#3-gleichnamige-rollen-eindeutig-oder-fehlerhaft).

## Punkte für die Katalog-Abstimmung

Die zehn Beispiele bilden keine vollständige Typenliste. Vor einer Freigabe müssen insbesondere die Pflichtwerte und alternative Rollen, die Richtung und Bedeutung von Prozentwerten, die Auslösewerte von Buttons, zulässige `common.states`, die Trennung von Transport und Lautstärke sowie Varianten für nur lesbare oder anders steuerbare Geräte entschieden werden. Neue Pflichtwerte ändern bestehende `v1`-Verträge nicht rückwirkend; dafür entsteht eine neue Capability-Version.
