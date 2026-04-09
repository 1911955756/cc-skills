---
name: sort-plan
description: Erzeugt sort_plan.csv aus inventory.csv mit Geräte-Routing (MASTER / MANUAL_SORT / SCREENSHOTS). Argument: Workdir-Pfad oder -Name
argument-hint: "<workdir>"
allowed-tools: Bash
---

Führe einen `photokit sort plan` aus.

Workdir: Falls `$ARGUMENTS` ein absoluter Pfad → direkt verwenden. Sonst `/data/work/$ARGUMENTS`.

Schritte:
1. Workdir bestimmen und prüfen ob `inventory.csv` vorhanden
2. Befehl ausführen:
   ```
   python3 -m photokit sort plan --workdir <workdir> --config /home/martin/PhotoKit/config.toml
   ```
3. Routing-Übersicht aus der Ausgabe zeigen (wie viele → MASTER, MANUAL_SORT, SCREENSHOTS)
4. Darauf hinweisen: `sort_plan.csv` kann vor Apply manuell bearbeitet werden (z.B. dst_root für vertrauliche Fotos ändern)
5. Nächsten Schritt nennen: `sort-apply` mit demselben Workdir
