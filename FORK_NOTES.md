# Fork Notes (fork/main)

## Fixes
- **P3C AMS mapping:** Values 37–43 are now mapped to trays 0–6
  (`filament_usage_tracker.py`). Previously, usage was attributed to the
  wrong tray or to none at all.
- **SD card prints:** The `print_id` is now passed to the tracker after the
  print is created (commit `3456fe2`). Without it, filament usage for prints
  started from the SD card was not recorded.

## Known limitations
- Older history entries were not corrected retroactively.
- Neither fix has been verified with a real print yet (as of 2026-12-11).

## Operations / migration (2026-12-11)
- Removed the old Bambu-Spoolman bridge (containers, network, image, folder).
- Archive: `~/bambu-spoolman-bridge.backup-2026-12-11.tar.gz`
- Spoolman data before migration: `~/spoolman-data.backup-2026-12-11/` (49 spools)
- Active compose file: `compose.yaml`. `docker-compose.yaml` is not used.
- Delete the fallback backups after 1–2 weeks of stable operation.# Fork-Notizen (fork/main)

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
