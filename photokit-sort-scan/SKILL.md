---
name: sort-scan
description: Scannt die Inbox-Verzeichnisse und baut inventory.csv. Optionales Argument: Workdir-Name (Standard: sort_YYYYMMDD)
argument-hint: "[workdir-name]"
allowed-tools: Bash
---

Führe einen `photokit sort scan` aus.

Workdir: Falls `$ARGUMENTS` angegeben, verwende `/data/work/$ARGUMENTS`. Sonst erzeuge `/data/work/sort_$(date +%Y%m%d)`.

Schritte:
1. Workdir bestimmen und anzeigen
2. Befehl ausführen:
   ```
   python3 -m photokit sort scan --config /home/martin/PhotoKit/config.toml --workdir <workdir>
   ```
   Optional für abweichende Quellen:
   ```
   python3 -m photokit sort scan --config /home/martin/PhotoKit/config.toml --workdir <workdir> --dirs <dir1> <dir2>
   ```
3. Ergebnis (Anzahl Dateien, Pfad der inventory.csv) zusammenfassen
4. Nächsten Schritt nennen: `sort-plan` mit demselben Workdir
