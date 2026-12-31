# Changelog

All notable changes are documented here. / Le modifiche importanti sono elencate qui.

## v0.9.0 — 2026-12-31
- **Automatic local key from the cloud** / **Recupero automatico della local key dal cloud.** When adding the integration you can now choose *Automatic*: enter the Tuya cloud project keys and pick the robot from the list — Device ID and Local key are filled in for you (you only add the local IP). The *Manual* path stays available.

## v0.8.5 — 2026-12-31
First public release. / Prima versione pubblica.

- Local integration for the Lefant M3 Max (Tuya-based), fork of [ha-lefant](https://github.com/Paol0B/ha-lefant) (Apache 2.0).
- DPS and command map adapted to the M3 Max; default protocol version 3.3.
- App-style Lovelace card (`custom:lefant-vacuum-card`).
- Italian and English translations.
- Optional live map via the Tuya cloud.
