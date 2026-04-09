---
name: rollover
description: Benennt Fujifilm X-T30 (und andere Kameras) Dateien mit Overflow-Counter um. Argument: Eingabeverzeichnis (relativ zu /data/photos/00_INBOX/ oder absolut)
argument-hint: "[input-verzeichnis]"
allowed-tools: Bash
---

Führe einen `photokit rollover rename` aus.

Eingabeverzeichnis:
- Kein Argument → `/data/photos/00_INBOX/FUJIFILM X-T30`
- Relativer Pfad → `/data/photos/00_INBOX/$ARGUMENTS`
- Absoluter Pfad → direkt verwenden

Schritte:
1. Eingabeverzeichnis bestimmen und Dateien zählen
2. Dry-Run (zeige max. 20 Umbenennungen zur Vorschau):
   ```
   python3 -m photokit rollover rename --input "<input>" --config /home/martin/PhotoKit/config.toml --dry-run --verbose
   ```
3. Ergebnis zeigen und Bestätigung einholen
4. Nach Bestätigung tatsächlich umbenennen:
   ```
   python3 -m photokit rollover rename --input "<input>" --config /home/martin/PhotoKit/config.toml
   ```
5. Zusammenfassung: umbenannt / übersprungen / Fehler
