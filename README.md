# Abteilungsbuch

Persönliche Lernhilfe für den Abteilungsdurchlauf in der Ausbildung: pro Abteilung die Abläufe Schritt für Schritt festhalten, dazu ein Spickzettel mit den wichtigsten Infos und Notizen mit Zeitstempel.

Es ist eine Web-App aus einer einzigen Seite. Man kann sie auf den Startbildschirm legen, und sie funktioniert danach auch offline.

## Auf den Startbildschirm

- **iPhone (Safari):** Seite öffnen → Teilen → „Zum Home-Bildschirm“.
- **Android (Chrome):** Seite öffnen → ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

## Wo die Daten liegen

Alle Einträge bleiben nur auf dem Gerät, im Speicher der App (localStorage). Es wird nichts an einen Server geschickt. Dieses Repository enthält nur den Code der App, keine Einträge.

Unter „Daten“ gibt es „Sicherung speichern“, damit lassen sich die Einträge sichern oder auf ein anderes Gerät bringen. Wer die App löscht oder die Websitedaten entfernt, verliert sonst alle Einträge.

Trag bitte keine Namen, Personaldaten oder vertraulichen Zahlen ein.

## Dateien

- `index.html`: die ganze App
- `sw.js`: Offline-Speicher
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png`: Name und Symbol für den Startbildschirm
