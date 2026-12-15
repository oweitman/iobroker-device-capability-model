# Vorschlag: vollständiger Capability-Katalog aus `DEVICES.md`

Status: Diskussionsgrundlage für die ioBroker-Core-Entwickler, 14.12.2026. **Keiner der Namen oder Verträge ist ein bereits freigegebener Standard.** Grundlage sind die 52 Gerätetemplates im unveränderten [DEVICES-Entwurf](drafts/DEVICES.md). Die Tabelle am Ende ordnet jedes Template zu. Die ebenfalls dort beschriebenen Kategorien dienen nur der Legacy-Erkennung und erzeugen keine eigenen Fähigkeiten.

## Deklaration und Prüfbarkeit

Die Fähigkeitskennung steht ausschließlich als vollständiger String in `common.capability`, zum Beispiel `"capability.thermostat.v1"`. Alle kurzen Kennungen in den Tabellen stehen für `capability.<Kennung>.v1`. Sie kann an einem Channel oder direkt an den beteiligten States stehen. Ein vorhandener Channel mit `common.capability` bestimmt die Fähigkeit seiner untergeordneten States. Tragen diese abweichende Werte, gilt der Channel; der Konflikt wird diagnostiziert. Ohne deklarierenden Channel bilden States mit demselben `common.capability`-Wert innerhalb eines Devices einen Kandidaten für **eine** Fähigkeitsinstanz. Rolle, `common.read`, `common.write`, `common.type`, `common.unit`, Wertebereich und gegebenenfalls `common.states` ordnen sie den Vertragsfeldern zu. IDs, Namen und Folder sind keine Zuordnungskriterien. Zwei gleichwertige States für ein einzelnes Pflichtfeld machen die Deklaration mehrdeutig; mehrere gleichartige Instanzen können durch getrennte deklarierende Channels abgegrenzt werden.

Eine Deklaration gilt nur, wenn alle Pflichtfelder eindeutig und alle beteiligten Werte vertragsgemäß sind. Zusätzliche States bleiben als solche verfügbar. `common.role` behält seine heutige Bedeutung; `common.capability` ersetzt dort keine Rolle. Ohne Deklaration läuft die bisherige Mustererkennung weiter. Eine ungültige, aber bekannte Deklaration ergibt einen Fehler und keinen bestätigten Treffer; eine unbekannte Kennung ergibt eine Diagnose und kann anschließend heuristisch erkannt werden. Die Einführung des Feldes und der Katalog selbst benötigen Core-Zustimmung.

**Notation:** `b` = boolean, `n` = number, `s` = string; `R` = lesbar und nicht schreibbar, `RW` = les- und schreibbar, `W` = nur schreibbar. `1 von {…}` verlangt genau einen eindeutig passenden Wert aus der Gruppe. `1+ aus {…}` verlangt mindestens einen, weitere sind erlaubt. Rollen in der Spalte „Weitere Felder“ sind optional, sofern der Eintrag nichts anderes sagt. Eine Fähigkeit beschreibt eine fachliche Funktion; ein früherer `DEVICES`-Gerätetyp wird häufig aus mehreren Fähigkeiten zusammengesetzt.

Der Katalog übernimmt **nicht** automatisch die großzügigen Regex des heutigen type-detectors. Die aufgeführten Rollen sind präzise Kandidaten für neue Deklarationen. Wo vorhandene Adapter andere Rollen oder Wertetypen nutzen, müssen zulässige Alternativen und ihre Semantik im Core besprochen werden. Das Ergänzen von `common.capability` ändert keine Objekt-ID und keine Alias- oder Skriptpfade; es normalisiert aber keine inkompatiblen Werte von selbst.

## A. Grundfunktionen und Gerätezustand

| Kennung | Pflichtfelder: Rolle, Typ, Zugriff, Einheit | Weitere Felder | Bedeutung und Grenze |
| --- | --- | --- | --- |
| `switch` | `1 von {switch, switch.light, switch.power}` · b/RW | `sensor.switch` oder `sensor.light` b/R | Unabhängiges Ein/Aus. `true=an`; eine numerische 0/1-Quelle benötigt eine Umwandlung oder eigens definierte Variante. |
| `action_button` | `button` · b/W | — | Einzelner auslösbarer Befehl ohne Zustandswert. Generische Rolle reicht nur mit eindeutigem Device-Kontext. |
| `button_event` | `button.press` · b/R | `button.long` b/R | Physisch empfangener Tastendruck; vom ausgehenden `action_button` getrennt. |
| `button_gesture` | `value.button.action` · s/R, unterstützte Werte in `common.states` | — | Eingehendes Tasterereignis, z. B. `single`, `double` oder `hold`. Jede State-Aktualisierung ist ein Ereignis, auch bei gleichem Wert. Der Adapter erkennt Gesten und legt Doppelklick- und Hold-Schwellen fest; Konsumenten werten nur das gemeldete Ereignis aus. Die State-Rolle ist neu vorzuschlagen. |
| `generic_level` | `level` · n/RW, `min` und `max` | `value` n/R | Semantisch noch unbekannter Stellwert. Konsumenten kennen nur Typ, Grenzen und Einheit; kein konkretes Gerät ableitbar. |
| `generic_percentage` | `level` · n/RW/%, 0–100 | `value` n/R/% | Prozentsteller ohne weitere Semantik; enger als `generic_level`. |
| `generic_reading` | `state` oder `value` · R, festgelegter Typ | — | Wert ohne fachlich bekannte Bedeutung; nur generische Anzeige, keine Geräteaktion. Als letzte Möglichkeit zu verwenden. |
| `off_timer` | `level.timer.off` · n/RW/s | — | Zeit bis zum Abschalten; `0=aus`, sofern der Gerätevertrag dies bestätigt. |
| `connectivity` | `indicator.maintenance.unreach` · b/R | `indicator.reachable` b/R als Legacy-Alternative | `true` bei `unreach` bedeutet offline. `indicator.reachable` hat entgegengesetzte Polarität und darf nur mit festgelegter Umrechnung gelten. |
| `battery` | Mindestens eines: `value.battery` n/R/% oder `value.voltage` n/R/V | `indicator.maintenance.lowbat` b/R; `value.battery` n/R/V als zu prüfende Alternative | Akkustand und Akkuspannung. Bei gleicher Rolle entscheiden Einheit und Vertrag; zwei gleichwertige Prozentwerte sind mehrdeutig. |
| `signal_strength` | `value.rssi` · n/R/dBm | — | Empfangsstärke des Geräts. |
| `maintenance` | `1+ aus {indicator.maintenance, indicator.maintenance.filter, indicator.maintenance.waste, indicator.maintenance.water}` · b/R | `indicator.maintenance.lowbat` b/R | Wartungsbedarf. Jeder benannte Untertyp bleibt als eigenes Feld erkennbar. |
| `error` | `indicator.error` · b/R | — | Allgemeiner Fehlerzustand; Diagnose-Details sind zusätzliche States, bis Rollen festgelegt sind. |
| `working` | `indicator.working` · b/R | `indicator.working.test` b/R | Laufender Vorgang oder Selbsttest, getrennt von der eigentlichen Funktion. |
| `direction` | Genau eines: `indicator.direction` b/R oder `value.direction` n/R | — | Bewegungsrichtung. Bedeutung der Zahlenwerte muss je Funktion vereinheitlicht werden; ohne diese Festlegung nur eingeschränkt nutzbar. |
| `transition` | `time.span` · n/RW/ms | — | Übergangsdauer für eine Stellwertänderung, etwa Lichtfarbe. Optionaler Kontext zu anderen Fähigkeiten. |

## B. Messungen, Umwelt und Warnungen

| Kennung | Pflichtfelder: Rolle, Typ, Zugriff, Einheit | Weitere Felder | Bedeutung und Grenze |
| --- | --- | --- | --- |
| `temperature` | `value.temperature` · n/R/°C | — | Eine Temperaturmessung. Zwei Messorte benötigen unterscheidbare Fähigkeitsinstanzen. |
| `humidity` | `value.humidity` · n/R/%, 0–100 | — | Relative Luftfeuchte. `value.humidity.absolute` wäre eine eigene Variante. |
| `illuminance` | `value.brightness` · n/R/lux | — | Beleuchtungsstärke; getrennt vom dimmbaren Stellwert. |
| `pressure` | `value.pressure` · n/R/mbar oder hPa | `value.pressure.tendency` s/R | Druckmessung und optionaler Trend. |
| `flow` | `value.flow` · n/R, definierte Volumen-/Zeiteinheit | — | Durchfluss; Flüssigkeit/Gas und Einheit sind im Vertrag zu präzisieren. |
| `fill_level` | `value.fill` · n/R, definierte Einheit | — | Füllstand. `%`, Volumen und Masse dürfen nicht ohne Umrechnung vermischt werden. |
| `air_quality_index` | `value.airquality` · n/R | — | Gesamtindex; zugrunde liegende Skala muss zum Vertrag gehören. |
| `air_pollutants` | `1+ aus {value.co, value.co2, value.no2, value.o3, value.ch2o, value.pm1, value.pm25, value.pm10, value.rn, value.tvoc, value.so2}` · n/R | Entsprechende Rollen mit Suffix `.level` | Konzentrationen einzelner Schadstoffe. Jedes Feld behält seine Stoffkennung; Einheit und qualitative Stufen werden je Stoff definiert. |
| `motion` | `sensor.motion` · b/R | — | `true=Bewegung`. Lux-Messung gehört zu `illuminance`. |
| `contact` | `sensor.contact` · b/R | — | Allgemeiner Kontakt; Öffnungsrichtung aus dem Kontext oder einer spezifischen Fähigkeit. |
| `door_contact` | `sensor.door` · b/R | — | Tür offen/geschlossen; genaue `true`-Polarität muss festgelegt werden. |
| `window_contact` | `sensor.window` · b/R | — | Fenster offen/geschlossen; genaue `true`-Polarität muss festgelegt werden. |
| `window_position` | `value.window` · n/R | — | Geschlossen, gekippt, offen. Werte und `common.states` werden im Vertrag normiert. |
| `fire_alarm` | `sensor.alarm.fire` · b/R | `value.severity` n/R, `indicator.alarm.muted` b/R, `indicator.working.test` b/R | Feueralarm; CO-Alarm ist eine getrennte Fähigkeit. |
| `co_alarm` | `sensor.alarm.co` · b/R | dieselben Alarmzusätze wie `fire_alarm` | Kohlenmonoxid-Alarm. |
| `flood_alarm` | `sensor.alarm.flood` · b/R | `value.severity` n/R | Wasser-/Überflutungsalarm. |
| `warning` | `value.warning` · definierter Typ/R | `weather.title.short`, `weather.title`, `date.start`, `date.end`, `weather.state`, `weather.chart.url` | Warnung mit Zeitraum und Beschreibung; Wertebereich/Schweregrad ist vor Freigabe festzulegen. |
| `uv_index` | `value.uv` · n/R | — | UV-Index; Skala im Katalog festlegen. |
| `wind` | `value.speed.wind` · n/R/km/h | `value.speed.wind.gust` n/R/km/h, `value.direction.wind` n/R/° | Windmessung; Richtungs-Strings des Legacy-Musters werden normalisiert oder bleiben Zusatzdaten. |
| `precipitation` | Mindestens eines: `value.precipitation.chance` n/R/% oder `value.precipitation.forecast.0` n/R/mm oder % | `value.precipitation.type` n/R | Niederschlagschance und -menge sind verschiedene Felder; nicht ohne Einheit zusammenführen. Forecast-Varianten werden pro Zeitraum gruppiert. |
| `sun_times` | `1+ aus {date.sunrise, date.sunset}` · s oder n/R | — | Auf-/Untergangszeit. Ein Zeitformat je Version verbindlich definieren. |

## C. Licht, Farbe und bewegliche Aktoren

| Kennung | Pflichtfelder: Rolle, Typ, Zugriff, Einheit | Weitere Felder | Bedeutung und Grenze |
| --- | --- | --- | --- |
| `brightness` | `level.dimmer` · n/RW/%, 0–100 | `value.dimmer` n/R/% | Stell- und optionaler Istwert der Dimmung. Schalten bleibt `switch`. |
| `color_temperature` | `level.color.temperature` · n/RW/K | — | Farbtemperatur einer Lampe; Kelvin, nicht Celsius. |
| `hue_saturation` | `level.color.hue` · n/RW/° | `level.color.saturation` n/RW/% | Farbwahl über H/S. Helligkeit ist getrennt. |
| `color_cie` | `level.color.cie` · s/RW | — | CIE-xy-Farbraum; Stringformat und gültige x/y-Bereiche festlegen. |
| `color_rgb_components` | `level.color.red`, `level.color.green`, `level.color.blue` · n/RW | `level.color.white` n/RW | Farbkanäle einer gemeinsamen Lichtfunktion; Wertebereich pro Kanal einheitlich festlegen. |
| `color_rgb` | `level.color.rgb` · s/RW | — | RGB als ein Wert; Beispielvertrag `#RRGGBB`. |
| `color_rgbw` | `level.color.rgbw` · s/RW | — | RGBW als ein Wert; Beispielvertrag `#RRGGBBWW`. |
| `light_effect` | `level.effect` · s oder n/RW mit `common.states` | — | Auswählbarer Effekt; Herstellerwerte brauchen eine dokumentierte Auswahl. |
| `blind_position` | `level.blind` · n/RW/%, 0–100 | `value.blind` n/R/%, `button.stop.blind` b/W | Behangposition: `0=geschlossen`, `100=geöffnet`. |
| `blind_buttons` | `button.open.blind`, `button.close.blind`, `button.stop.blind` · b/W | — | Beschattung ohne absoluten Positionssteller. |
| `blind_tilt` | `level.tilt` n/RW/% oder die drei Tasten `button.open.tilt`, `button.close.tilt`, `button.stop.tilt` b/W | `value.tilt` n/R/% | Lamellenneigung; Tasten- und Prozentvariante müssen als Vertragsvarianten getrennt geprüft werden. |
| `gate` | `switch.gate` · b/RW | `value.blind` n/R/%, `button.stop` b/W, `indicator.opened`, `indicator.closed` b/R | Torbewegung; `true=öffnen` und `false=schließen` nur nach Bestätigung im Core-Vertrag. |
| `lock` | `switch.lock` · b/RW | `sensor.lock` b/R, `button` b/W | Verriegelung; nach bestehender Rolle `true=entriegelt`, `false=verriegelt`. Türkontakt bleibt getrennt. |
| `pump` | `switch.pump` · b/RW | `level.pump` n/RW | Pumpensteuerung; Messwerte für Durchfluss, Druck und Strom sind eigene Fähigkeiten. |

## D. Klima, Luftführung und Filter

| Kennung | Pflichtfelder: Rolle, Typ, Zugriff, Einheit | Weitere Felder | Bedeutung und Grenze |
| --- | --- | --- | --- |
| `thermostat` | `level.temperature` oder mindestens eines aus `level.temperature.heating`, `level.temperature.cooling` · n/RW/°C | `value.temperature` n/R/°C, `level.mode.thermostat` s oder n/RW, `value.mode.thermostat` s oder n/R, `value.valve` n/R/% | Zieltemperatur und Regelzustand. Getrennte Heiz-/Kühl-Sollwerte können beide vorhanden sein; ihre Paarung und Betriebsmodi sind vor Freigabe zu präzisieren. |
| `air_conditioner_mode` | `level.mode.airconditioner` · s oder n/RW mit `common.states` | `value.mode.airconditioner` s oder n/R | Betriebsart der Klimaanlage; Temperatureinstellung bleibt `thermostat`, Power `switch`. |
| `fan_speed` | `level.mode.fan` · n/RW mit `common.states` | `level.speed` n/RW | Lüfterstufe. Ist `level.speed` eine kontinuierliche Drehzahl, benötigt sie eine gesonderte Variante statt doppelter Stellwerte. |
| `fan_swing` | Genau eines: `level.mode.swing` n/RW oder `switch.mode.swing` b/RW | — | Oszillation; die beiden Befehlsformen haben verschiedene Typen und dürfen nur als ausdrücklich erlaubte Alternativen gelten. |
| `airflow_direction` | `level.mode.airflow` · s oder n/RW mit `common.states` | — | Richtung des Luftstroms. |
| `filter_condition` | `1+ aus {value.filter, value.filter.carbon}` · n/R/% | `indicator.maintenance.filter` b/R | Filterzustand; Standardfilter und Aktivkohle sind verschiedene Felder. Ein reines Wartungsflag gehört zur Fähigkeit `maintenance`. |
| `boost_mode` | `1 von {switch.boost, switch.mode.boost}` · b/RW | — | Zeitweise Leistungsanhebung, etwa bei Thermostat oder Luftreiniger. |
| `party_mode` | `switch.mode.party` · b/RW | — | Vorübergehender Thermostatmodus. |

## E. Energie und elektrische Messungen

| Kennung | Pflichtfelder: Rolle, Typ, Zugriff, Einheit | Weitere Felder | Bedeutung und Grenze |
| --- | --- | --- | --- |
| `electric_power` | `value.power` · n/R/W | — | Momentane Wirkleistung; Vorzeichenregeln für Bezug/Einspeisung festlegen. |
| `electric_current` | `value.current` · n/R/A | — | Stromstärke; der bisherige Detektor akzeptiert teils mA, Adapter können in A umrechnen. |
| `electric_voltage` | `value.voltage` · n/R/V | — | Spannung. Bei Batterien kann dieselbe State-Rolle zum `battery`-Vertrag gehören; die Capability-Deklaration schafft den Kontext. |
| `electric_frequency` | `value.frequency` · n/R/Hz | — | Netz-/Generatorfrequenz. |
| `energy_consumed` | `value.energy.consumed` · n/R/Wh | — | Kumulierte verbrauchte Energie; kein momentaner Leistungswert. |
| `energy_exported` | `value.energy.exported` · n/R/Wh | — | Kumulierte ins Netz eingespeiste Energie, etwa `total_returned` eines Shelly 3EM. Die Rolle ist neu vorzuschlagen; `value.energy.produced` beschreibt Erzeugung und ist nicht gleichbedeutend mit Einspeisung. |

## F. Medien, TV und Kamera

| Kennung | Pflichtfelder: Rolle, Typ, Zugriff, Einheit | Weitere Felder | Bedeutung und Grenze |
| --- | --- | --- | --- |
| `media_transport` | `media.state` · s/R, `common.states` mit `play`, `pause`, `stop` | `button.play`, `button.pause`, `button.stop`, `button.next`, `button.prev` b/W; `media.seek` n/RW/% | Wiedergabestatus und Transport. Numerische oder boolesche Legacy-Zustände benötigen Normalisierung oder eine freigegebene Variante. |
| `media_metadata` | `1+ aus {media.title, media.artist, media.album}` · s/R | `media.cover` s/R, `media.duration` n/R/s, `media.elapsed` n/R/s, `media.track`, `media.episode`, `media.season`, `media.player.name`, `media.player.type` s/R | Aktueller Inhalt; Wiedergabebefehle und Lautstärke sind getrennt. |
| `media_modes` | Mindestens eines: `media.mode.shuffle` b/RW oder `media.mode.repeat` n/RW | — | Shuffle und Repeat mit normierten Bedeutungen der Repeat-Werte. |
| `volume` | `level.volume` · n/RW/%, mit `min` und `max` | `value.volume` n/R/%, `media.mute` b/RW, `button.volume.up` und `button.volume.down` b/W | Lautstärke eines Geräts. |
| `volume_group` | `level.volume.group` · n/RW/% | `value.volume.group` n/R/%, `media.mute.group` b/RW | Lautstärke einer Gruppe, getrennt vom einzelnen Player. |
| `tv_remote` | `media.key` · s/W, `common.states` mit erlaubten Tasten | — | Fernbedienungstaste; konkrete Codes und Sendeverhalten im Vertrag festlegen. |
| `tv_input` | `media.input` · s oder n/RW mit `common.states` | — | Eingangsquelle; stabile interne Werte, lokalisierte Anzeigen. |
| `tv_app` | `media.app` · s/RW mit `common.states` | — | App-Auswahl, wenn das Gerät sie anbietet. |
| `tv_art_mode` | `switch.mode.art` · b/RW | — | TV-Kunstmodus, unabhängig von Power. |
| `camera_stream` | `link.camera` · s/R | — | Adresse eines Kamerastreams; URL-Schema und Zugriffsrechte klären. |
| `camera_focus` | `switch.camera.autofocus` · b/RW | — | Automatischer Fokus. |
| `camera_white_balance` | `switch.camera.autowhitebalance` · b/RW | — | Automatischer Weißabgleich. |
| `camera_image` | `switch.camera.brightness` · b/RW nach Legacy-Tabelle | — | Bildhelligkeitsfunktion. Die boolesche Rolle im Quelltemplate ist fachlich fragwürdig; vor Freigabe Rolle und Wertevertrag prüfen. |
| `camera_night_mode` | `switch.camera.nightmode` · b/RW | — | Nachtmodus. |
| `camera_position` | `level.camera.position` · n/RW | — | Kameraposition; Wertebereich/Achse sind im Quelltemplate unklar, daher nur Platzhaltervertrag. |

## G. Saugroboter und Haushaltsstatus

| Kennung | Pflichtfelder: Rolle, Typ, Zugriff, Einheit | Weitere Felder | Bedeutung und Grenze |
| --- | --- | --- | --- |
| `vacuum_run` | `switch.power` · b/RW | `switch.pause` b/RW, `value.state` s oder n/R | Start/Rückkehr gemäß Vacuum-Rolle; die boolesche Bedeutung ist **nicht** das allgemeine Ein/Aus von `switch`. Eigene Capability verhindert Fehlbedienung. |
| `vacuum_cleanup_mode` | `level.mode.cleanup` · s oder n/RW mit `common.states` | — | Reinigungsintensität, z. B. Eco/Normal/Turbo. |
| `vacuum_run_mode` | `level.mode.vacuum` · s oder n/RW mit `common.states` | `value.vacuum.phase` s/R | Arbeitsart bzw. aktuelle Phase; von Reinigungsintensität getrennt. |
| `vacuum_work_mode` | `level.mode.work` · s oder n/RW mit `common.states` | — | Weitere Arbeits-/Geschwindigkeitsstufe, falls das Gerät sie separat anbietet. |
| `vacuum_supplies` | `1+ aus {value.water, value.waste, value.usage.filter, value.usage.brush, value.usage.brush.side, value.usage.sensors}` · n/R/% | `indicator.maintenance.water`, `indicator.maintenance.waste` b/R | Verbrauchsmaterial und Behälter; jeder Wert ist ein eigenes benanntes Feld. |
| `vacuum_progress` | `value.progress` · n/R/% | `value.vacuum.phase` s/R | Fortschritt des aktuellen Auftrags. |
| `vacuum_home` | `button.home` · b/W | — | Rückkehr zur Station. |
| `vacuum_map` | `vacuum.map.base64` · s/R | — | Kartenbild; große Nutzdaten und Aktualisierung sind noch zu regeln. |

## H. Wetter, Ort und Bilddaten

| Kennung | Pflichtfelder: Rolle, Typ, Zugriff, Einheit | Weitere Felder | Bedeutung und Grenze |
| --- | --- | --- | --- |
| `weather_condition` | Mindestens eines: `weather.icon` oder `weather.state` · s/R | der jeweils andere Wert | Aktuelle Wetterlage als Symbol und/oder Beschreibung. Icon-Code und Text dürfen nicht als dieselbe Information behandelt werden. |
| `weather_forecast_day` | `value.temperature.min.forecast.N`, `value.temperature.max.forecast.N` · n/R/°C | `weather.icon.forecast.N`, `date.forecast.N`, `dayofweek.forecast.N`, `weather.state.forecast.N`, `value.temperature.forecast.N`, `value.pressure.forecast.N`, `value.humidity.forecast.N`, `value.precipitation.forecast.N`, `value.temperature.windchill.forecast.N`, `value.temperature.feelslike.forecast.N`, `value.speed.wind.forecast.N`, `value.direction.wind.forecast.N`, `weather.direction.wind.forecast.N`, `weather.icon.wind.forecast.N` | Ein Tageszeitraum pro Rollenindex `N`; Index aus **Rolle**, nicht aus State-ID oder Folder. Die alte Tabelle verlangt zusätzlich ein Icon für Tag 0; das bleibt als diskutierte Option. |
| `weather_chart` | Mindestens eines: `weather.chart.url` oder `weather.chart.url.forecast` · s/R | — | Links auf Verlaufs- und Vorhersagegrafik als getrennte Felder, getrennt von Rohdaten. |
| `weather_source` | `location` · s/R | — | Ortsbezeichnung der Wetterquelle; keine GPS-Koordinaten. |
| `geo_coordinates` | `value.gps.longitude`, `value.gps.latitude` · n/R/° | `value.gps.elevation`, `value.gps.radius`, `value.gps.accuracy` n/R | Geografischer Punkt mit zwei States. |
| `geo_encoded` | `value.gps` · s/R | `value.gps.elevation`, `value.gps.radius`, `value.gps.accuracy` n/R | Legacy-String mit Breite/Länge; Format verbindlich festlegen oder in `geo_coordinates` auflösen. |
| `image` | `icon` · s/R | — | Bild-/Icon-URL. Die Rolle `icon` ist sehr generisch; MIME-Typ, URL-Zugriff und Aktualisierung sind zu klären. |

`weather_forecast_day` ist ein Sonderfall für wiederholte Daten: Die Rollen `…forecast.0`, `…forecast.1` usw. tragen bereits einen fachlichen Index. Der Katalog darf daher aus einer Menge gleich deklarierter States mehrere Tagesinstanzen bilden. Solche **rollenbasierten Wiederholungsregeln** müssen ausdrücklich im Vertrag stehen; beliebige State-Namen oder Folder dürfen keine Instanzen erzeugen. Falls diese Sonderregel den Core unnötig belastet, wäre eine einfachere Listen-Capability mit standardisiertem Eintragsschema zu prüfen. Das ist eine offene Entwurfsentscheidung.

### Querschnittswerte aus `DEVICES.md`

Die meisten Gerätetemplates wiederholen dieselben optionalen Rollen: `indicator.maintenance.unreach`, `indicator.maintenance.lowbat`, `indicator.maintenance`, `indicator.error`, `indicator.working`, `value.battery` und `value.rssi`. Im vorgeschlagenen Modell gehören sie zu `connectivity`, `battery`, `maintenance`, `error`, `working` beziehungsweise `signal_strength`. Das verhindert, dass jede fachliche Fähigkeit dieselben Diagnosefelder erneut definieren muss. Stromdaten (`value.power`, `value.current`, `value.voltage`, `value.energy.consumed`, `value.frequency`) werden ebenso in eigene Messfähigkeiten zerlegt. Ein State wird nur einmal strukturell gespeichert; wenn mehrere Fähigkeiten denselben Wert benötigen, kann ein Konsument die Ergebnisse eines Devices zusammensetzen.

## Zuordnung aller 52 bisherigen Gerätetemplates

In der Spalte „Kern“ stehen Fähigkeiten, die aus den bisherigen Pflichtzeilen des Templates entstehen. Die Spalte „Weitere“ nennt die wichtigsten bisher optionalen Funktionen. **Q** steht für die oben beschriebenen Querschnittswerte `connectivity`, `battery`, `signal_strength`, `maintenance`, `error` und `working`, soweit der Adapter sie tatsächlich anbietet. **E** steht für die einzelnen elektrischen Messfähigkeiten aus Abschnitt E. Die Zuordnung ist ein Entwurf, keine automatische Migration: Ein alter Template-Treffer ist weiterhin heuristisch; deklarierte Fähigkeiten müssen ihren jeweiligen Vertrag erfüllen.

| `DEVICES`-Typ | Kern im vorgeschlagenen Katalog | Weitere bisherige Felder / Entscheidung |
| --- | --- | --- |
| `airCondition` | `thermostat` + `air_conditioner_mode` | `fan_speed`, `fan_swing`, `airflow_direction`, `switch`, `humidity`, `filter_condition`, E, Q. Der Quelltyp erlaubt mehrere Sollwertvarianten. |
| `airPurifier` | `fan_speed` + `filter_condition` | `switch`, `fan_swing`, `airflow_direction`, `off_timer`, E, Q. Der Quelltyp verlangt mindestens einen Filterzustand. |
| `airQuality` | `air_quality_index` | `air_pollutants`, `temperature`, `humidity`, `pressure`, Q. Jede Schadstoffrolle bleibt ein eigenes Feld. |
| `blindButtons` | `blind_buttons` | `blind_tilt`, `direction`, Q. Keine absolute Position voraussetzen. |
| `blinds` | `blind_position` | `blind_tilt`, `direction`, Q. |
| `button` | `action_button` | Q. Ausgehender Befehl. |
| `buttonSensor` | `button_event` | Langdruck, Q. Eingehendes Ereignis. |
| `camera` | `camera_stream` | `camera_focus`, `camera_white_balance`, `camera_image`, `camera_night_mode`, `camera_position`, Q. |
| `chart` | **Keine fachliche Capability ableitbar** | E-Charts-Template ohne verpflichtende State-Rolle. Bleibt Präsentationsobjekt; eine spätere Chart-Capability bräuchte ein eigenes Datenschema. |
| `cie` | `color_cie` | `brightness`, `color_temperature`, `light_effect`, `switch`, `transition`, `off_timer`, E, Q. |
| `coAlarm` | `co_alarm` | Schweregrad, Stummschaltung, Test, Q. |
| `contact` | `contact` | Q. Keine Tür-/Fensterbedeutung ohne weiteren Kontext. |
| `ct` | `color_temperature` | `brightness`, `switch`, `light_effect`, `transition`, `off_timer`, E, Q. |
| `dimmer` | `brightness` | `switch`, `light_effect`, `transition`, `off_timer`, E, Q. |
| `door` | `door_contact` | Q. Kategorie-Erkennung bleibt Legacy-Fallback. |
| `electricity` | `1+ aus {electric_power, electric_current, electric_voltage, energy_consumed, electric_frequency}` | Q. Jeder Messwert ist einzeln deklarierbar; kein künstlicher Komplettzähler nötig. |
| `fan` | `fan_speed` | `switch`, `fan_swing`, `airflow_direction`, `off_timer`, E, Q. |
| `fillLevel` | `fill_level` | Q. Einheit entscheidet über Prozent-/Volumenvariante. |
| `fireAlarm` | `fire_alarm` | `co_alarm`, Schweregrad, Stummschaltung, Test, Q. |
| `floodAlarm` | `flood_alarm` | Q. |
| `flow` | `flow` | Q. |
| `gate` | `gate` | `direction`, Q. Offene/geschlossene Endkontakte bleiben in der Gate-Fähigkeit. |
| `hue` | `hue_saturation` | `brightness`, `color_temperature`, `light_effect`, `switch`, `transition`, E, Q. |
| `humidity` | `humidity` | Q. |
| `illuminance` | `illuminance` | Q. |
| `image` | `image` | Q. |
| `info` | `generic_reading`, **nur bei festgelegtem State-Typ** | Allgemeines `state` ohne Fachsemantik ergibt keine spezifische Fähigkeit. Q. |
| `levelSlider` | `generic_level` | `switch`, `working`, Q. Einheit und Grenzen zwingend angeben. |
| `light` | `switch` | `light_effect`, `off_timer`, E, Q. |
| `location` | `geo_coordinates` | Höhe, Radius, Genauigkeit, Q. |
| `locationOne` | `geo_encoded` | Kann später in `geo_coordinates` überführt werden; Q. |
| `lock` | `lock` | `door_contact`, `direction`, Q. Verriegelung und Türöffnung getrennt. |
| `mediaPlayer` | `media_transport` | `media_metadata`, `media_modes`, `volume`, Q. Playername/Modell gehören zu Metadaten. |
| `motion` | `motion` | `illuminance`, Q. |
| `percentage` | `generic_percentage` | Q. Ohne zusätzliche Rolle bleibt die konkrete Bedeutung offen. |
| `pressure` | `pressure` | Q. |
| `pump` | `pump` | `temperature`, `pressure`, `flow`, E, Q. |
| `rgb` | `color_rgb_components` | `brightness`, `color_temperature`, `light_effect`, `switch`, `transition`, E, Q. |
| `rgbSingle` | `color_rgb` | `brightness`, `color_temperature`, `light_effect`, `switch`, `transition`, E, Q. |
| `rgbwSingle` | `color_rgbw` | `brightness`, `color_temperature`, `light_effect`, `switch`, `transition`, E, Q. |
| `socket` | `switch` | `off_timer`, E, Q. |
| `temperature` | `temperature` | `humidity`, Q. |
| `thermostat` | `thermostat` | `temperature`, `humidity`, `window_contact`, `boost_mode`, `party_mode`, `switch`, E, Q. Ventilwert bleibt ein Feld des Thermostats. |
| `tv` | `switch` + `tv_remote` | `media_transport`, `tv_input`, `tv_app`, `tv_art_mode`, `volume`, Q. Power und Fernbedienung bleiben unabhängig. |
| `vacuumCleaner` | `vacuum_run` + `1 von {vacuum_cleanup_mode, vacuum_run_mode}` | `vacuum_work_mode`, `vacuum_supplies`, `vacuum_progress`, `vacuum_home`, `vacuum_map`, `battery`, Q. Die drei Mode-Rollen dürfen nicht vermischt werden. |
| `volume` | `volume` | Q. |
| `volumeGroup` | `volume_group` | Q. |
| `warning` | `warning` | Zeitraum, Titel, Icon und Beschreibung als Felder. |
| `weatherCurrent` | `temperature` + `weather_condition` | `precipitation`, `pressure`, `humidity`, `uv_index`, `wind`, Q. |
| `weatherForecast` | `weather_forecast_day` | `wind`, `sun_times`, `weather_chart`, `weather_source`; Tagesindex aus Rollen. |
| `window` | `window_contact` | Q. Offener Fensterkontakt ist semantisch vom allgemeinen Kontakt getrennt. |
| `windowTilt` | `window_position` | Q. Werte `0=geschlossen`, `1=offen`, `2=gekippt` aus dem Quelltemplate. |

Die fünf späteren Kategorieabschnitte in `DEVICES.md` (`door`, `window`, `blind`, `gate`, `light`) werden nicht als zusätzliche Templates gezählt. Ihre Rollen oder Enum-Zuordnungen helfen nur bei der Legacy-Erkennung. Eine ausdrücklich deklarierte Fähigkeit benötigt keine Übersetzung ihres Gerätenamens oder einer Raum-/Funktions-Enum.

## Zwei gleichwertige Deklarationsformen

Ein Thermostat kann seine Fähigkeit am Channel deklarieren: `device.thermostat` hat `common.capability = "capability.thermostat.v1"`; darunter liegen zum Beispiel `device.thermostat.Setpoint` mit `common.role = "level.temperature"` und `device.thermostat.Actual` mit `common.role = "value.temperature"`. Der resultierende Eintrag ist eine Thermostat-Fähigkeit mit Soll- und Istwert. Die frei gewählten State-Namen spielen für die Zuordnung keine Rolle.

Ohne Channel können dieselben beiden States direkt jeweils `common.capability = "capability.thermostat.v1"` erhalten. Innerhalb des Devices werden sie über ihre Rollen den beiden Vertragsfeldern zugeordnet. Ein weiteres `level.temperature` mit derselben Capability wäre ohne zusätzliche Abgrenzung mehrdeutig. Trägt ein deklarierender Channel `capability.thermostat.v1`, ein untergeordneter State jedoch `capability.temperature.v1`, gewinnt die Channel-Deklaration; die abweichende State-Angabe wird als Konflikt gemeldet.

## Punkte für die Core-Diskussion

1. **Vertragsvarianten und Einheiten:** Welche vorhandenen `common.role`-, Typ-, Zugriffs- und Einheitskombinationen gelten unmittelbar, und welche erfordern Umrechnung oder eine neue Version? Vor allem die alten `DEVICES`-Regex sind dafür allein zu unscharf.
2. **Mehrere Instanzen ohne Channel:** Wie werden zwei gleichartige Funktionen innerhalb eines Devices unterschieden, ohne State-Namen oder Folder semantisch auszuwerten? Bis dahin sind getrennte deklarierende Channels der eindeutige Weg.
3. **Mehrere Fähigkeiten unter einem Channel:** Die festgelegte Priorität der Channel-Deklaration lässt für darunterliegende States keine abweichende direkte Capability zu. Für solche Fälle braucht der Adapter getrennte Channels oder eine mit dem Core abgestimmte Erweiterung.
4. **Listen und Wiederholungen:** Soll `weather_forecast_day` mit Rollenindex weitergeführt werden, oder soll ein einheitliches Listenschema die Tagesinstanzen repräsentieren?
5. **Katalogpflege:** Wer prüft neue Kennungen, Pflichtfelder, semantische Polarität und Versionswechsel, damit Entwickler vor Veröffentlichung eine noch fehlende Fähigkeit ergänzen lassen können?

## Veränderungsnachweis

- 15.12.2026: `energy_exported` als Vorschlag für kumulierte Netzeinspeisung ergänzt; die dafür vorgesehene State-Rolle `value.energy.exported` benötigt noch eine Abstimmung mit den Core-Entwicklern.
- 15.12.2026: `button_gesture` für eingehende String-Ereignisse ergänzt; Gestenerkennung und Zeitgrenzen liegen beim Adapter. Die vorgesehene State-Rolle `value.button.action` benötigt noch eine Abstimmung mit den Core-Entwicklern.


