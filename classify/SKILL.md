---
name: classify
description: CLIP-basierte Bildklassifikation (Person/Landschaft/Tier/Dokument/...). Bereits klassifizierte Bilder werden übersprungen. Argument: Verzeichnis
argument-hint: "<verzeichnis>"
allowed-tools: Bash
---

Führe `photokit classify scan` aus.

Eingabeverzeichnis: Falls `$ARGUMENTS` absoluter Pfad → direkt. Sonst `/data/photos/$ARGUMENTS`.

Schritte:
1. Verzeichnis bestimmen und Bildanzahl anzeigen
2. Scan starten (bereits klassifizierte werden übersprungen):
   ```
   python3 -m photokit classify scan \
     --input <verzeichnis> \
     --config /home/martin/PhotoKit/config.toml
   ```
   Hinweis: Erster Lauf lädt CLIP-Modell (~500 MB). Danach bleibt es im RAM.
3. Nach dem Scan automatisch Report anzeigen:
   ```
   python3 -m photokit classify report \
     --config /home/martin/PhotoKit/config.toml
   ```
4. Ergebnis zusammenfassen: wie viele Bilder pro Kategorie, Hinweis auf XMP:Subject-Tags

Hinweis: Mit `--force` werden bereits klassifizierte Bilder neu verarbeitet.
