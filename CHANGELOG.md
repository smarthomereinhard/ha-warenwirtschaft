# Änderungen

## 1.1.0 – 30.12.2026

### Neu
- **Liste „Noch klären“** (`klaeren.yaml`): Unbekannte Artikel bleiben mit Uhrzeit, Lagerort und dem davor gescannten Artikel stehen, im Testmodus auch mit dem online gefundenen Namen. Im Dashboard unter *Wareneingang* lassen sie sich der Reihe nach benennen und einräumen.

### Behoben
- **Skripte wurden beim Laden als Paket abgeschaltet** („Only one type can be specified“): Leere Selektoren wie `text: {}` verwirft Home Assistant beim Zusammenführen von Paketen. Sie stehen jetzt als `text:` in `skripte.yaml`. Wer 1.0.0 nutzt, sollte das unbedingt übernehmen.

### Beim Aktualisieren
1. In Home Assistant die To-do-Liste **WWS Klaeren** anlegen (*Local To-do*), sie muss `todo.wws_klaeren` heißen.
2. `klaeren.yaml` neu nach `/config/packages/warenwirtschaft/` kopieren. `skripte.yaml` ersetzen und deine Anpassungen (z. B. `wws_ansage`) wieder eintragen, oder nur den neuen Schritt in `wws_unbekannt` und die geänderten Selektoren übernehmen.
3. Die Karten „Noch klären“ und „Was ist das?“ aus `dashboard/warenwirtschaft.yaml` übernehmen.
4. Home Assistant neu starten.

## 1.0.0 – 14.11.2026

- Erste Version.
