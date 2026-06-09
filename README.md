# MyImmo — Privates Immobilien-Management

Eine schlanke, eigenständige Web-App zur privaten Verwaltung von Immobilien:
Objekte, Mieter, Einnahmen & Kosten, Nebenkostenabrechnungen, Kredite,
Verbrauch, Jahresberichte und Bankgespräch-Kalkulationen.

## Aufbau

Die gesamte Anwendung ist eine einzelne, in sich geschlossene Datei
(`index.html`). HTML, CSS und JavaScript sind eingebettet; externe
Abhängigkeiten werden über CDN geladen:

- [Supabase JS](https://supabase.com/) — Authentifizierung & Datenhaltung
- Google Fonts (Fraunces, Outfit)

## Lokal starten

Da die App ein reines Frontend ist, genügt ein statischer Webserver:

```bash
# Python
python3 -m http.server 8000

# oder Node
npx serve .
```

Anschließend `http://localhost:8000` im Browser öffnen.

## Konfiguration

Die Supabase-Verbindung wird in `index.html` über `SUPABASE_URL` und
`SUPABASE_ANON_KEY` konfiguriert. Der Anon-Key ist für die Client-Nutzung
vorgesehen; der Zugriffsschutz erfolgt über Row Level Security (RLS) in
Supabase.

## Features

- 📊 Dashboard mit Kennzahlen
- 🏠 Objekt- und Mieterverwaltung
- 💰 Einnahmen- und Kostenerfassung
- 📋 Nebenkostenabrechnung (druckfertig, gemäß § 556 BGB / BetrKV)
- 🏦 Kredit- und Refinanzierungsübersicht
- 📈 Jahresbericht und Bankgespräch-Kalkulation
- 🌙 Hell-/Dunkelmodus
- 📱 Responsive mit mobiler Navigation
