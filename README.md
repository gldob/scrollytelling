# Von früh bis spät: Die Rottal Auto AG

Interaktives Scrollytelling-Projekt, das einen typischen Betriebstag im Busnetz der Rottal Auto AG (Region Sursee / Ruswil) mit [MapLibre GL JS](https://maplibre.org/) und [Scrollama](https://github.com/russellsamora/scrollama) visualisiert.

Die App läuft vollständig statisch als **Cloudflare Workers Static Assets** (Free Tier, ohne Worker-Skript).

## Projektstruktur

```text
.
├── public/                 # Statische Web-Assets (werden auf Cloudflare deployed)
│   ├── index.html          # Story-Schritte & Layout
│   ├── style.css           # Styling & Responsive-Anpassungen
│   ├── app.js              # Karten-, Scroll- und Fahrzeug-Animation
│   ├── trips.geojson       # Aufbereitete, minifizierte Fahrplandaten
│   └── _headers            # Cache- und CORS-Header für Cloudflare
├── transform.py            # Filtert GTFS-Rohdaten auf Agency 819 (Rottal Auto AG)
├── build_geojson.py        # Generiert public/trips.geojson für einen Stichtag
├── wrangler.jsonc          # Cloudflare Workers Konfiguration (inkl. Custom Domain)
└── package.json            # Wrangler-Skripte (dev / deploy)
```

## Lokale Entwicklung

Voraussetzung: [Node.js](https://nodejs.org/) (inkl. `npm`).

```bash
# Abhängigkeiten installieren (Wrangler)
npm install

# Lokalen Cloudflare-Workers-Dev-Server starten
npm run dev
```

## Deployment auf Cloudflare Workers (Free Tier)

In `wrangler.jsonc` ist die Custom Domain `rottal-scrollytelling.gionluca.ch` vorkonfiguriert. Da keine `main`-Datei definiert ist, werden alle Dateien aus `public/` direkt über das Cloudflare-Edge-CDN mit unbegrenzten statischen Anfragen im Free-Tarif ausgeliefert.

### Per Wrangler CLI

```bash
# Einmalig bei Cloudflare anmelden
npx wrangler login

# Statische Assets deployen
npm run deploy
```

### Per Cloudflare Git-Integration

Im Cloudflare Dashboard unter **Workers & Pages → Create → Import a repository**:
- **Build command**: *(leer lassen)*
- **Deploy command**: `npx wrangler deploy`

### Einbindung in eine bestehende Astro-Seite

Alle Asset-Pfade in `public/index.html` und `public/app.js` sind relativ (`style.css`, `app.js`, `./trips.geojson`). Die App kann daher sowohl über die eigene Subdomain (`https://rottal-scrollytelling.gionluca.ch`) als auch direkt als statisches Unterverzeichnis (z. B. `public/rottal-scrollytelling/`) oder per `<iframe>` in eine bestehende Astro-Seite eingebunden werden.

## Fahrplandaten (GTFS) aktualisieren

Die GTFS-Rohdaten (`gtfs_raw/`) und gefilterten Daten (`gtfs_filtered/`) sind aufgrund ihrer Größe per `.gitignore` ausgeschlossen. Um `public/trips.geojson` neu zu erzeugen:

1. Aktuellen GTFS-Datensatz von [opentransportdata.swiss](https://opentransportdata.swiss/) in `gtfs_raw/` ablegen (aktuell verwendeter Stichtag: `19.06.2026`).
2. Python-Umgebung aktivieren (benötigt `pandas`):
   ```bash
   python transform.py
   ```
3. In `build_geojson.py` das gewünschte Stichtagsdatum (`target_date_str`, Format `YYYYMMDD`) prüfen und ausführen:
   ```bash
   python build_geojson.py
   ```
   Das Skript erzeugt direkt eine kompakte `public/trips.geojson`.
