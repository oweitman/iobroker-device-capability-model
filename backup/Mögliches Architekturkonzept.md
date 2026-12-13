# Architektur-Konzept: Semantisches Geräte- & Funktionsmodell für ioBroker

## 1. Zielsetzung & Problemstellung

Aktuell vermischt die Objekt-Hierarchie in ioBroker (`device` -> `channel` -> `state`)
häufig zwei unterschiedliche Perspektiven:

1. **Die technische/physische Sicht** (Wie kommuniziert der Adapter mit
   der Hardware oder API?)
2. **Die funktionale/semantische Sicht** (Welche konkreten Funktionen bietet
   das Gerät dem Nutzer oder einer Visualisierung?)

**Ziel dieses Konzepts:**

- **Klare Trennung:** Adapter kapseln hersteller- und protokollspezifische Besonderheiten.
- **Abstraktion:** ioBroker stellt nach oben (Visualisierungen, Sprachassistenten,
  Matter, Logik-Engines) eine einheitliche, abstrakte Sicht auf Geräte und
  Dienste bereit.
- **Komposition statt starrer Typen:** Komplexe Geräte (z. B. Wetterstationen,
  Multi-Aktoren, Mediaplayer) oder Web-Dienste werden nicht als monolithische
  Spezialfälle abgebildet, sondern setzen sich modular aus standardisierten
  Bausteinen zusammen.

---

## 2. Semantische Definition der Ebenen

### Ebene 1: `device` (Die physische oder logische Instanz)

Ein `device` repräsentiert die **adressierbare Gesamt-Einheit**, den **Dienst**
oder das **Endgerät**.

- **Bei physischer Hardware:** Das Stück Hardware mit eigener Identität
  (z. B. IP-Adresse, Zigbee-IEEE, Seriennummer).
- **Bei Bridge-/Server-Architekturen:** Sowohl der Server/Hub (für globale
  Verwaltungsfunktionen) als auch jedes verwaltete Endgerät (z. B. jeder einzelne
  Player eines Music-Servers).
- **Bei Web-/Cloud-Diensten:** Eine eigenständige Datenquelle, ein Account oder
  ein abonnierter Feed (z. B. ein spezifischer RSS-Feed, ein Kalender, eine Wetter-Location).
- **Wichtige Regel:** Ein `device` enthält **keine** fachlichen Messwerte oder
  Steuerbefehle direkt unterhalb seiner Ebene, sondern dient als Container für
  standardisierte `channels` und Meta-Informationen (`info`).

### Ebene 2: `channel` (Die abstrakte Funktionseinheit / "Capability")

Ein `channel` ist **kein** beliebiger Ordner, sondern die **kleinste vollständige,
standardisierte Funktionseinheit (Capability / Trait)**, die von Konsumenten
(z. B. Visualisierungen) ohne Kenntnis des Adapters verstanden werden kann.

- **Modularität:** Ein `device` kann beliebig viele `channels` kombinieren.
- **Multi-Instanz-Fähigkeit:** Ein `device` darf denselben Capability-Typ mehrfach
  besitzen (z. B. 2x `climate_sensor` für Innen/Außen bei einer Wetterstation
  oder 2x `alarm_clock` bei einem Radio). Die Unterscheidung erfolgt über den
  Channel-Namen und Metadaten (z. B. Räume/Funktionen), nicht über veränderte State-Namen.
- **Kapselung von Spezialitäten:** Hersteller- oder protokollspezifische
  Datenpunkte, die nicht in das abstrakte Modell passen, werden in einem
  separaten, ungetypten Channel (z. B. `native` oder `raw`) abgelegt,
  den generische Visualisierungen ignorieren.

### Ebene 3: `state` (Der atomare Datenpunkt)

Ein `state` ist der einzelne Messwert, Status oder Steuerbefehl innerhalb einer Capability.

- Datentyp (`common.type`), Rolle (`common.role`), Einheit (`common.unit`) und
  Wertebereiche (`min`/`max`) sind durch die Capability-Definition des
  übergeordneten Channels **verbindlich vorgegeben**.

---

## 3. Architektur-Muster & Beispiele

### Muster A: Multi-Funktions-Hardware (Beispiel: Wetterstation)

Eine Wetterstation kombiniert mehrere logische Einzelgeräte in einer Hardware-Box.

```text
adapter.0
 └── wetterstation_garten [device] (Physische Hardware)
      ├── info [channel: device_info]          -> online, battery, rssi
      ├── indoor [channel: climate_sensor]     -> temperature, humidity
      ├── outdoor [channel: climate_sensor]    -> temperature, humidity, pressure
      ├── wind [channel: wind_sensor]          -> speed, gust, direction
      ├── forecast [channel: weather_forecast] -> temp_min, temp_max, condition_icon
      └── native [channel: raw]                -> herstellerspezifische Kalibrierungsdaten
```

### Muster B: Client-Server-Systeme (Beispiel: Lyrion / Squeezebox)

Server und Endgeräte werden als getrennte Devices modelliert, damit Endgeräte räumlich zugeordnet werden können.

```text
squeezeboxrpc.0
 ├── lyrion_server [device] (Der Dienst / Hub)
 │    ├── info [channel: service_info]         -> connected, version
 │    └── library [channel: media_library]     -> rescan, total_tracks
 │
 └── player_wohnzimmer [device] (Logisches Endgerät)
      ├── info [channel: device_info]          -> ip, mac, model, online
      ├── player [channel: media_player]       -> state, volume, mute, title, artist, cover_url
      ├── power [channel: switch]              -> on
      ├── display [channel: dimmer]            -> brightness (optional, nur falls Hardware vorhanden)
      └── alarm_1 [channel: alarm_clock]       -> enabled, time, volume
```

### Muster C: Web-Infodienste & Dynamische Listen (Beispiel: RSS-Feed)

Dynamische Inhalte (wie 20 News-Artikel oder Kalender-Termine) werden **nicht**
als dynamische Channels angelegt, um den Objektbaum stabil zu halten. Stattdessen
kommen Listen- und Fokus-Capabilities zum Einsatz.

```text
rssfeed.0
 └── tagesschau [device] (Abonnierte Datenquelle)
      ├── info [channel: service_info]         -> online, last_update, error
      ├── feed [channel: news_feed]            -> title, item_count, refresh, items_json (standardisiertes Array)
      └── latest [channel: news_article]       -> title, summary, url, image_url, published (für einfache Widgets/TTS)
```

---

## 4. Leitlinien für Adapterentwickler & Core

1. **Verbindliche Capability-Bibliothek:** Der ioBroker-Core definiert einen
   Katalog an abstrakten Capabilities (z. B. `switch`, `dimmer`, `climate_sensor`,
   `media_player`, `news_feed`) inklusive Pflicht- und optionalen States.
2. **Explizite Deklaration statt Raten:** Ein `channel` deklariert in seinen
   Metadaten (`common`), welche Capability er implementiert
   (z. B. `common.capability = "climate_sensor"`). Aufwendige Heuristiken
   zur Geräteerkennung entfallen.
3. **Trennung von Struktur und Dynamik:** Objektbäume (`device`/`channel`) bilden
   statische Fähigkeiten ab. Dynamische Mengen (Listen, Arrays, Suchergebnisse)
   gehören als standardisiertes JSON in einen definierten State innerhalb
   einer Listen-Capability.

4. **Konsumenten-Unabhängigkeit:** Visualisierungen, Sprachassistenten und
   Bridges (z. B. Matter) binden sich ausschließlich an die abstrakten
   Capabilities der Channels – niemals an adapter-spezifische Objektpfade.

## Links zur bestehenden iobroker Dokumentation

### Object schema

https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/objectsschema.md

### stateroles

https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/stateroles.md

### devices/channels

https://github.com/ioBroker/ioBroker.type-detector/blob/master/DEVICES.md
