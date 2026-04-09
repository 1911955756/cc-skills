---
name: sort-apply
description: Führt sort_plan.csv aus: kopiert Dateien ins Ziel, verschiebt Originale nach 99_DELETE. Argument: Workdir-Pfad oder -Name
argument-hint: "<workdir>"
allowed-tools: Bash
---

Führe einen `photokit sort apply` aus.

Workdir: Falls `$ARGUMENTS` ein absoluter Pfad → direkt verwenden. Sonst `/data/work/$ARGUMENTS`.

Schritte:
1. Workdir bestimmen und prüfen ob `sort_plan.csv` vorhanden
2. Zuerst Dry-Run zeigen (max. 20 Zeilen Vorschau):
   ```
   python3 -m photokit sort apply --workdir <workdir> --config /home/martin/PhotoKit/config.toml --dry-run
   ```
3. Ergebnis des Dry-Runs zeigen und den Nutzer fragen ob er fortfahren möchte
4. Nach Bestätigung echten Apply ausführen:
   ```
   python3 -m photokit sort apply --workdir <workdir> --config /home/martin/PhotoKit/config.toml
   ```
5. Abschlusszusammenfassung: OK / Fehler / Originale in 99_DELETE
