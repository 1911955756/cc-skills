---
name: dedupe
description: Findet Duplikate zwischen Inbox und MASTER (scan → plan → apply). Argument: optionaler Workdir-Name
argument-hint: "[workdir-name]"
allowed-tools: Bash
---

Führe den vollständigen `photokit dedupe` Workflow aus (scan → plan → apply).

Workdir: `/data/work/dedupe_$ARGUMENTS` oder `/data/work/dedupe_$(date +%Y%m%d)` wenn kein Argument.

Schritte:
1. Scan (Archiv + Inbox gemeinsam):
   ```
   python3 -m photokit dedupe scan \
     --input /data/photos/10_MASTER /data/photos/00_INBOX \
     --workdir <workdir>
   ```
2. Kandidaten-Anzahl zeigen

3. Plan erstellen:
   ```
   python3 -m photokit dedupe plan --workdir <workdir>
   ```
4. Gefundene Duplikate auflisten (Anzahl, Gesamtgröße)
5. Nutzer fragen ob Apply ausgeführt werden soll

6. Nach Bestätigung:
   ```
   python3 -m photokit dedupe apply \
     --workdir <workdir> \
     --quarantine /data/work/quarantine \
     --dry-run
   ```
   Dann nochmal Bestätigung, dann ohne `--dry-run`

7. Abschlussbericht
