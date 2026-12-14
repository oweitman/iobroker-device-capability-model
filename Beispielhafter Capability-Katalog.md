# Beispielhafter Capability-Katalog

Status: Diskussionsentwurf, Stand 14.12.2026. Diese zehn Einträge erläutern ausgewählte Fähigkeiten aus dem [vollständigen Capability-Katalog-Vorschlag](Capability-Katalog-Vorschlag.md) für [das vorgeschlagene Geräte- und Capability-Modell](README.md). Sie sind aus häufigen Typen und Rollen der bisherigen [DEVICES-Dokumentation](drafts/DEVICES.md) abgeleitet. Namen, Pflichtwerte und Werteverträge sind noch nicht vom ioBroker-Core freigegeben.

## Leseregeln für die Einträge

- Die vollständige Fähigkeitskennung, etwa `capability.thermostat.v1`, steht in `common.capability` an einem **Channel oder State**. Ein Channel ist optional. Die in den Tabellen genannten Rollen bleiben in `common.role` der States; vorhandene IDs und Namen müssen für die Deklaration nicht geändert werden.
- Ohne deklarierenden Channel bilden States mit demselben `common.capability`-Wert innerhalb eines Devices einen Kandidaten für eine Fähigkeitsinstanz. Rolle, Lese-/Schreibrecht, Typ und Einheit ordnen jeden State einem Feld zu. Können zwei gleiche Instanzen dadurch nicht getrennt werden, sind separate deklarierende Channels nötig; Folder oder Namen sind keine Trennmerkmale.
- **Pflicht** bedeutet: genau ein passender State, sofern beim Eintrag keine Alternative angegeben ist. **Optional** bedeutet: null oder ein passender State. Die Zuordnung verwendet Rolle, Typ, Lese-/Schreibrecht, Einheit und weitere angegebene Metadaten; State-ID und Anzeigename sind frei.
- Ein vorhandener optionaler State muss ebenfalls zum Vertrag passen. Weitere States im Geltungsbereich sind erlaubt, gehören aber nicht zur Capability und werden als `extraStates` ausgegeben. Hat ein Channel selbst `common.capability`, hat diese Angabe Vorrang vor abweichenden Angaben auf seinen States; ein Konflikt wird diagnostiziert.
- `R` steht für `common.read=true`, `W` für `common.write=true`; `–` bedeutet `false`. Herstellerwerte müssen in die festgelegte Darstellung umgewandelt werden. Eine bekannte Deklaration mit fehlenden oder mehrdeutigen Pflichtwerten liefert keine deklarierte Fähigkeit.
- Die Beispielpfade sind absichtlich kurz. Alle Geräte liegen als eigenständige `device`-Objekte unter einer Adapterinstanz; Folder können eingefügt werden. Ältere Adapter können ihre bestehenden Pfade beibehalten und Fähigkeiten direkt an States deklarieren.

## Übersicht und Zerlegung bisheriger Gerätetypen

| Nr. | Vorgeschlagene Fähigkeit | Aus bisherigen DEVICES-Typen              | Abgrenzung                                                                              |
| --- | ---------------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------- |
| 1   | `capability.switch.v1`       | `light`, `socket`, `dimmer`, `thermostat` | Eigenständige Ein/Aus-Funktion; Helligkeit, Klima und Energie sind andere Fähigkeiten.     |
| 2   | `capability.brightness.v1`   | `dimmer`, `ct`, `hue`, `rgb`              | Dimmwert und Rückmeldung; Schalten und Farbwahl sind andere Fähigkeiten.                   |
| 3   | `capability.temperature.v1`  | `temperature`, `airQuality`, `thermostat` | Reine Temperaturmessung; Feuchte und Sollwertregelung sind andere Fähigkeiten.          |
| 4   | `capability.humidity.v1`     | `humidity`, `temperature`, `thermostat`   | Reine Feuchtemessung; Temperatur ist eine andere Fähigkeit.                               |
| 5   | `capability.motion.v1`       | `motion`, `camera`                        | Bewegungsereignis; Beleuchtungsstärke und Batterie sind andere Fähigkeiten.                |
| 6   | `capability.blind_position.v1` | `blinds`                              | Sollposition, Istposition und Stopp einer Beschattung; Tasten und Lamellenneigung sind eigene Fähigkeiten. |
| 7   | `capability.thermostat.v1`   | `thermostat`, `airCondition`              | Zieltemperatur und optionaler Istwert oder Betriebsmodus; separates Power bleibt `switch`. |
| 8   | `capability.lock.v1`         | `lock`                                    | Ver- und Entriegeln mit Rückmeldung; Türkontakt ist eine andere Fähigkeit.              |
| 9   | `capability.media_transport.v1` | `mediaPlayer`, `tv`                  | Wiedergabestatus und Transport; Metadaten, Lautstärke und Power sind andere Fähigkeiten. |
| 10  | `capability.battery.v1`      | optionale Batterie-Zeilen vieler Typen    | Geräteweite Akkuwerte; gemeinsame Fähigkeit statt Wiederholung in jeder Funktion.            |

Diese Zerlegung ist eine **Kandidatenentscheidung**. Insbesondere `blind_position`, `thermostat` und `media_transport` sind Beispiele für eine fachlich zusammengehörige Funktion mit mehreren States. Solche Fähigkeiten können einen Channel verwenden oder durch gleiche `common.capability`-Werte ihrer States innerhalb eines Devices gebildet werden. Ein nur lesbarer Schaltstatus ohne Steuerbefehl erfüllt `switch.v1` nicht; dafür wäre eine eigene Sensor-Fähigkeit zu definieren oder der State bleibt zunächst zusätzlich beziehungsweise wird legacy erkannt.

## 1. `capability.switch.v1`

**Bedeutung:** Eine unabhängig schaltbare Ein/Aus-Funktion. `true` bedeutet an, `false` aus. Ein Schalter für eine Lampe und ein Schalter für eine Steckdose verwenden dieselbe Fähigkeit; die Art des Devices entsteht nicht aus dem State-Namen.

| Wert     | Pflicht | State-Rolle     | Typ     | R/W | Weitere Regeln                             |
| -------- | ------- | --------------- | ------- | --- | ------------------------------------------ |
| `set`    | ja: eine Variante | `switch`, `switch.light` oder `switch.power` | boolean | R/W | `true=an`, `false=aus` |
| `actual` | nein    | `sensor.switch` oder `sensor.light` | boolean | R/– | Rückmeldung, wenn vom Setzwert verschieden |

```text
plug.0.steckdose [device]
└── power [channel; capability=capability.switch.v1]
    ├── POWER_SET [state; role=switch.power; type=boolean; read=true; write=true]
    └── POWER_ACTUAL [state; role=sensor.switch; type=boolean; read=true; write=false]
```

**Ergebnis:** `switch.v1` mit `set → POWER_SET` und `actual → POWER_ACTUAL`. Ein numerischer Herstellerwert `0/1` muss vor der Deklaration in boolean übersetzt werden. Quelle: bisherige [`light`](drafts/DEVICES.md#light-switch-light)- und [`socket`](drafts/DEVICES.md#socket-socket)-Muster.

Ist nur der Setz-State vorhanden, kann er `common.capability=capability.switch.v1` direkt selbst tragen. Das [Legacy-Beispiel ohne deklarierenden Channel](Beispiele.md#10-fähigkeit-direkt-am-state-eines-unveränderten-legacy-baums) zeigt diese Variante ohne Änderung der State-ID.

## 2. `capability.brightness.v1`

**Bedeutung:** Eine einstellbare Helligkeit. Ein/Aus ist eine getrennte Fähigkeit.

| Wert     | Pflicht | State-Rolle    | Typ    | R/W | Weitere Regeln                                         |
| -------- | ------- | -------------- | ------ | --- | ------------------------------------------------------ |
| `set`    | ja      | `level.dimmer` | number | R/W | `%`, `min=0`, `max=100`; `0` ist niedrigste Helligkeit |
| `actual` | nein    | `value.dimmer` | number | R/– | `%`, Wertebereich 0–100                                |

```text
light.0.lampe [device]
└── dimmer [channel; capability=capability.brightness.v1]
    ├── LEVEL [state; role=level.dimmer; type=number; unit=%; min=0; max=100; read=true; write=true]
    └── LEVEL_ACTUAL [state; role=value.dimmer; type=number; unit=%; read=true; write=false]
```

**Ergebnis:** `brightness.v1` mit Setzwert und Rückmeldung. Wenn die Lampe separat ein- und ausgeschaltet wird, erhält sie zusätzlich `switch.v1`, mit oder ohne eigenen Channel. Quelle: bisheriges [`dimmer`](drafts/DEVICES.md#light-dimmer-dimmer)-Muster.

## 3. `capability.temperature.v1`

**Bedeutung:** Eine gemessene Temperatur, unabhängig davon, ob dasselbe Device auch Feuchte oder andere Werte liefert.

| Wert     | Pflicht | State-Rolle         | Typ    | R/W | Weitere Regeln                                                   |
| -------- | ------- | ------------------- | ------ | --- | ---------------------------------------------------------------- |
| `actual` | ja      | `value.temperature` | number | R/– | `°C`; eine andere Herstellereinheit wird vom Adapter umgerechnet |

```text
sensor.0.zimmer [device]
└── TEMPERATURE [state; capability=capability.temperature.v1; role=value.temperature; type=number; unit=°C; read=true; write=false]
```

**Ergebnis:** Eine direkt am State deklarierte Temperatur-Fähigkeit mit `actual → TEMPERATURE`; kein Channel ist nötig. Zwei unabhängige Messorte am selben Device können zwei getrennte States mit derselben Capability und Rolle sein; ihre Instanzzuordnung muss eindeutig sein. Quelle: bisheriges [`temperature`](drafts/DEVICES.md#temperature-temperature)-Muster.

## 4. `capability.humidity.v1`

**Bedeutung:** Eine relative Feuchtemessung. Temperaturwerte desselben Sensors sind eine separate Fähigkeit.

| Wert     | Pflicht | State-Rolle      | Typ    | R/W | Weitere Regeln              |
| -------- | ------- | ---------------- | ------ | --- | --------------------------- |
| `actual` | ja      | `value.humidity` | number | R/– | `%`, gültiger Bereich 0–100 |

```text
sensor.0.zimmer [device]
└── HUMIDITY [state; capability=capability.humidity.v1; role=value.humidity; type=number; unit=%; read=true; write=false]
```

**Ergebnis:** Eine direkt deklarierte Feuchte-Fähigkeit. Das Device kann parallel `temperature.v1` besitzen, ohne einen gemeinsamen „Klima“-Channel zu benötigen. Quelle: bisheriges [`humidity`](drafts/DEVICES.md#humidity-humidity)-Muster.

## 5. `capability.motion.v1`

**Bedeutung:** Erkennung von Bewegung. `true` bedeutet Bewegung erkannt.

| Wert       | Pflicht | State-Rolle     | Typ     | R/W | Weitere Regeln                          |
| ---------- | ------- | --------------- | ------- | --- | --------------------------------------- |
| `detected` | ja      | `sensor.motion` | boolean | R/– | `true=Bewegung`, `false=keine Bewegung` |

```text
sensor.0.flur [device]
└── PIR [state; capability=capability.motion.v1; role=sensor.motion; type=boolean; read=true; write=false]
```

**Ergebnis:** `motion.v1` ohne Channel. Ein gleichzeitig gemessener Lux-Wert ist keine zweite Bewegungsinformation und kann mit `capability.illuminance.v1` seine eigene Fähigkeit direkt am State erhalten. Quelle: bisheriges [`motion`](drafts/DEVICES.md#motion-sensor-motion)-Muster.

## 6. `capability.blind_position.v1`

**Bedeutung:** Position und Stoppbefehl eines Rollladens oder einer Jalousie. Eine reine Tastensteuerung und die Lamellenneigung werden als eigene Fähigkeiten beschrieben.

| Wert             | Pflicht | State-Rolle         | Typ     | R/W | Weitere Regeln                                            |
| ---------------- | ------- | ------------------- | ------- | --- | --------------------------------------------------------- |
| `positionSet`    | ja      | `level.blind`       | number  | R/W | `%`, `min=0`, `max=100`; `0=geschlossen`, `100=geöffnet`  |
| `positionActual` | nein    | `value.blind`       | number  | R/– | `%`, gleiche Richtung                                     |
| `stop`           | nein    | `button.stop.blind` | boolean | –/W | Auslösekommando; Wertsemantik noch im Katalog festzulegen |

```text
blind.0.fenster [device]
└── behang [channel; capability=capability.blind_position.v1]
    ├── TARGET [state; role=level.blind; type=number; unit=%; min=0; max=100; read=true; write=true]
    ├── POSITION [state; role=value.blind; type=number; unit=%; read=true; write=false]
    └── STOP [state; role=button.stop.blind; type=boolean; read=false; write=true]
```

**Ergebnis:** `blind_position.v1` mit Zielposition, Istposition und Stopp. Eine nur über Öffnen/Schließen-Tasten steuerbare Beschattung verwendet `capability.blind_buttons.v1`; eine separat einstellbare Lamellenneigung verwendet `capability.blind_tilt.v1`. Quelle: bisherige [`blinds`](drafts/DEVICES.md#blinds-or-shutter-blinds)- und [`blindButtons`](drafts/DEVICES.md#blinds-controlled-only-by-buttons-blindbuttons)-Muster.

## 7. `capability.thermostat.v1`

**Bedeutung:** Regelung einer Zieltemperatur. Istwert und Betriebsart können zur selben Fähigkeit gehören; Power, Batterie und Feuchte sind andere Fähigkeiten.

| Wert         | Pflicht | State-Rolle             | Typ    | R/W | Weitere Regeln                                                        |
| ------------ | ------- | ----------------------- | ------ | --- | --------------------------------------------------------------------- |
| `target`     | ja: mindestens eine Sollwertvariante | `level.temperature`, `level.temperature.heating` oder `level.temperature.cooling` | number | R/W | `°C`; Heiz- und Kühlsollwert dürfen beide vorhanden sein |
| `actual`     | nein    | `value.temperature`     | number | R/– | `°C`                                                                  |
| `modeSet`    | nein    | `level.mode.thermostat` | string oder number | R/W | Bei auswählbaren Modi kann `common.states` die Werte benennen |
| `modeActual` | nein    | `value.mode.thermostat` | string oder number | R/– | gleiche Modussemantik, soweit verfügbar |
| `valve`      | nein    | `value.valve`           | number | R/– | `%`, Ventilstellung |

```text
climate.0.heizkörper [device]
└── regelung [channel; capability=capability.thermostat.v1]
    ├── Soll [state; role=level.temperature; type=number; unit=°C; min=5; max=30; read=true; write=true]
    ├── Ist [state; role=value.temperature; type=number; unit=°C; read=true; write=false]
    └── Modus [state; role=level.mode.thermostat; type=string; states=AUTO/MANUAL/VACATION; read=true; write=true]
```

**Ergebnis:** `thermostat.v1` mit allgemeinem Sollwert, optionalem Istwert und optionalem Modus. Alternativ kann ein Adapter einen Heizsollwert, einen Kühlsollwert oder beide bereitstellen. Die genaue Paarung von Sollwerten und Betriebsmodi ist im vollständigen Katalog noch als Core-Entscheidung markiert. Quelle: bisheriges [`thermostat`](drafts/DEVICES.md#thermostat-thermostat)-Muster.

Ohne Channel können `Soll` und `Ist` jeweils `common.capability=capability.thermostat.v1` erhalten. Bei demselben Device gruppiert der Detektor sie über diese Kennung und ordnet sie durch `level.temperature` mit Schreibrecht beziehungsweise `value.temperature` ohne Schreibrecht den Feldern `target` und `actual` zu. Das [vollständige Beispiel ohne Channel](Beispiele.md#11-mehrteilige-fähigkeit-ohne-channel) zeigt das erwartete Ergebnis. Ein zweiter gleichwertiger Sollwert für dasselbe Vertragsfeld im selben Device macht die Zuordnung mehrdeutig; ein unterscheidbarer Heiz- oder Kühlsollwert ist dagegen ein eigenes Feld.

## 8. `capability.lock.v1`

**Bedeutung:** Ver- und Entriegeln. Die Werte folgen der bestehenden `switch.lock`-Semantik: `true=entriegelt`, `false=verriegelt`.

| Wert          | Pflicht | State-Rolle   | Typ     | R/W | Weitere Regeln                        |
| ------------- | ------- | ------------- | ------- | --- | ------------------------------------- |
| `setUnlocked` | ja      | `switch.lock` | boolean | R/W | `true=entriegelt`, `false=verriegelt` |
| `isUnlocked`  | nein    | `sensor.lock` | boolean | R/– | gleiche Bedeutung; Rückmeldung        |

```text
lock.0.haustür [device]
└── schloss [channel; capability=capability.lock.v1]
    ├── COMMAND [state; role=switch.lock; type=boolean; read=true; write=true]
    └── STATUS [state; role=sensor.lock; type=boolean; read=true; write=false]
```

**Ergebnis:** `lock.v1` mit Befehl und Rückmeldung. Der Türkontakt `sensor.door` gehört zu einer eigenen Fähigkeit, weil offen/geschlossen nicht dasselbe wie ver-/entriegelt ist. Quelle: bisheriges [`lock`](drafts/DEVICES.md#lock-lock)-Muster.

## 9. `capability.media_transport.v1`

**Bedeutung:** Wiedergabestatus und Transport eines Players. Metadaten, Lautstärke, Stummschaltung und Verbindung sind eigene Fähigkeiten.

| Wert     | Pflicht | State-Rolle    | Typ     | R/W | Weitere Regeln                                               |
| -------- | ------- | -------------- | ------- | --- | ------------------------------------------------------------ |
| `state`  | ja      | `media.state`  | string  | R/– | `common.states` enthält `play`, `pause`, `stop`; Herstellerwerte umwandeln |
| `play`   | nein    | `button.play`  | boolean | –/W | Auslösekommando                                              |
| `pause`  | nein    | `button.pause` | boolean | –/W | Auslösekommando                                              |
| `stop`   | nein    | `button.stop`  | boolean | –/W | Auslösekommando                                              |
| `next`   | nein    | `button.next`  | boolean | –/W | Auslösekommando                                              |
| `prev`   | nein    | `button.prev`  | boolean | –/W | Auslösekommando                                              |
| `seek`   | nein    | `media.seek`   | number  | R/W | `%`, Position innerhalb des Mediums                          |

```text
media.0.wohnzimmer [device]
└── wiedergabe [channel; capability=capability.media_transport.v1]
    ├── PLAYER_STATE [state; role=media.state; type=string; states=play/pause/stop; read=true; write=false]
    └── PLAY [state; role=button.play; type=boolean; read=false; write=true]
```

**Ergebnis:** `media_transport.v1` mit Status und Play-Befehl. Ein Player ohne Transportbefehle erfüllt mit `media.state` weiterhin den Pflichtwert. `media.title` und `media.artist` gehören zu `capability.media_metadata.v1`; `level.volume` und `media.mute` gehören zu `capability.volume.v1`. Diese Funktionen können am selben Device separat deklariert werden. Quelle: bisheriges [`mediaPlayer`](drafts/DEVICES.md#media-player-mediaplayer)-Muster.

## 10. `capability.battery.v1`

**Bedeutung:** Gerätezustand des Akkus oder der Batterie. Diese Fähigkeit gehört zum Device und wird nicht in jeder anderen Funktion wiederholt; der Channel ist optional.

| Wert      | Pflicht                                  | State-Rolle                              | Typ     | R/W | Weitere Regeln                                              |
| --------- | ---------------------------------------- | ---------------------------------------- | ------- | --- | ----------------------------------------------------------- |
| `percent` | mindestens einer aus `percent`/`voltage` | `value.battery`                          | number  | R/– | `%`, Bereich 0–100                                          |
| `voltage` | mindestens einer aus `percent`/`voltage` | `value.voltage` **oder** `value.battery` | number  | R/– | `V`; falls `value.battery`, Unterscheidung über die Einheit |
| `low`     | nein                                     | `indicator.maintenance.lowbat`           | boolean | R/– | `true` bedeutet niedriger Batteriestand                     |

```text
sensor.0.flur [device]
└── akku [channel; capability=capability.battery.v1]
    ├── PCT [state; role=value.battery; type=number; unit=%; read=true; write=false]
    ├── VOLT [state; role=value.battery; type=number; unit=V; read=true; write=false]
    └── LOWBAT [state; role=indicator.maintenance.lowbat; type=boolean; read=true; write=false]
```

**Ergebnis:** `battery.v1` mit zwei Messwerten trotz gleicher State-Rolle. Zwei Prozentwerte in derselben Fähigkeitsinstanz wären für `percent` mehrdeutig und machten die Deklaration ungültig. Die erlaubte alternative Spannungsrolle ist eine bewusst zu prüfende Katalogentscheidung; im bestehenden Rollen-Katalog ist `value.voltage` die spezifischere Spannungsrolle. Quelle: Batterie-Zeilen vieler [DEVICES-Typen](drafts/DEVICES.md#devices) und das [Beispiel zu doppelten Rollen](Beispiele.md#3-gleichnamige-rollen-eindeutig-oder-fehlerhaft).

## Punkte für die Katalog-Abstimmung

Diese zehn Beispiele erläutern einen Teil der Fähigkeiten im [vollständigen Vorschlag](Capability-Katalog-Vorschlag.md). Vor einer Freigabe müssen insbesondere Pflichtwerte und alternative Rollen, die Richtung und Bedeutung von Prozentwerten, die Auslösewerte von Buttons, zulässige `common.states` sowie Varianten für nur lesbare oder anders steuerbare Geräte entschieden werden. Neue Pflichtwerte ändern bestehende `v1`-Verträge nicht rückwirkend; dafür entsteht eine neue Capability-Version.
