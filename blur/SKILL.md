---
name: blur
description: Bewertet Schärfe der Bilder im MASTER und quarantiniert unscharfe Aufnahmen (scan → report → apply). Argument: Jahresordner z.B. 2025, oder leer für kompletten MASTER
argument-hint: "[jahr]"
allowed-tools: Bash
---

Führe den vollständigen `photokit blur` Workflow aus.

Eingabe:
- Argument angegeben (z.B. `2025`) → `/data/photos/10_MASTER/$ARGUMENTS`
- Kein Argument → `/data/photos/10_MASTER`

Workdir: `/data/work/blur_$ARGUMENTS` oder `/data/work/blur_$(date +%Y%m%d)`

Schritte:
1. Scan:
   ```
   python3 -m photokit blur scan \
     --input <input> \
     --workdir <workdir>
   ```

2. Report zeigen:
   ```
   python3 -m photokit blur report --workdir <workdir>
   ```
   Verteilung (VERY_BLURRY / BLURRY / OK / SHARP / VERY_SHARP) und die 10 unschärfsten Bilder anzeigen

3. Nutzer fragen ob unscharfe Bilder in Quarantäne verschoben werden sollen

4. Nach Bestätigung Dry-Run:
   ```
   python3 -m photokit blur apply \
     --workdir <workdir> \
     --quarantine /data/photos/97_BLUR \
     --dry-run
   ```
   Dann nochmal Bestätigung, dann ohne `--dry-run`

5. Abschlussbericht
