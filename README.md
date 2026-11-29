# Hauptdeck

Eigenes, schnelles Startmenü im LCARS-Stil für Samsung-Tizen-TVs — als [TizenBrew](https://github.com/reisxd/TizenBrew)-Modul.

- App-Kacheln mit D-Pad-Navigation (Pfeiltasten + OK), Start über `tizen.application.launch`
- Reine statische Web-App, keine Tracker, kein Nachladen
- Back-Taste führt zurück ins TizenBrew-Menü

## Entwicklung

```bash
python3 -m http.server 8123   # dann http://localhost:8123/app/ öffnen
```

Im Browser werden App-Starts nur als Toast simuliert (keine Tizen-API).

## Installation auf dem TV

In TizenBrew als GitHub-Modul hinzufügen (`user/repo`), oder als npm-Modul, sobald veröffentlicht.

Die App-IDs in `app/index.html` (`APPS`-Array) sind auf einem QE55QN90AATXXN (Tizen 6) verifiziert.
