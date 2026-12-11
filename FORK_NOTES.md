# Fork-Notizen (fork/main)

## Fixes
- **P3C-AMS-Mapping:** Die Werte 37–43 werden auf die Trays 0–6 abgebildet
  (`filament_usage_tracker.py`). Vorher wurde der Verbrauch dem falschen Tray
  oder gar keinem zugeordnet.
- **SD-Karten-Druck:** Die `print_id` wird nach dem Anlegen an den Tracker
  weitergegeben (Commit `3456fe2`). Ohne sie wurde der Verbrauch für Drucke
  von der SD-Karte nicht verbucht.

## Bekannte Einschränkungen
- Ältere History-Einträge wurden nicht rückwirkend korrigiert.
- Beide Fixes sind noch nicht an einem echten Druck verifiziert (Stand 2026-12-11).

## Betrieb / Migration (2026-12-11)
- Alte Bambu-Spoolman-Bridge entfernt (Container, Netzwerk, Image, Ordner).
- Archiv: `~/bambu-spoolman-bridge.backup-2026-12-11.tar.gz`
- Spoolman-Daten vor der Migration: `~/spoolman-data.backup-2026-12-11/` (49 Spulen)
- Aktive Compose-Datei: `compose.yaml`. `docker-compose.yaml` wird nicht benutzt.
- Rückfallebenen nach 1–2 Wochen stabilem Betrieb löschen.
