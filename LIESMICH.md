# K+S Website — vollständiges Hosting-Paket

Stand: 9. Juli 2026. Enthält die komplette Website, direkt hochladbar auf deinen Server.

## Inhalt

```
index.html            Startseite (inkl. neuer Datenrettung-Box, 2×2-Grid)
glasfaser.html        Glasfaser Weißenhasel
datenrettung.html     NEU — Datenrettung mit Datenphoenix-Formular
impressum.html        Impressum
datenschutz.html      Datenschutz (mit Datenphoenix-Formular-Absatz)
Bilder/               Alle Bilder (inkl. datenphoenix-logo.svg, datenrettung-festplatte.jpg)
fonts/                Barlow, Barlow Condensed, Share Tech Mono (woff2 + fonts.css)
```

## Hochladen

Den **gesamten Inhalt** dieses Ordners per FTP/SFTP ins Web-Root deines Servers laden (dort, wo aktuell die alte index.html liegt). Vorhandene Dateien überschreiben.

## Was neu ist gegenüber deinem letzten GitHub-Stand

1. **index.html** — vierte Service-Box „Datenrettung" (mit Datenphoenix-Logo + „Autorisierter Partner"), Grid auf 2×2 umgestellt, alle „Anfragen"-Buttons auf gleicher Höhe (`margin-top:auto`), Service-Bilder höher (150px statt 95px).
2. **datenrettung.html** — komplett neu.
3. **datenschutz.html** — entspricht deinem GitHub-Stand (bereits mit Datenphoenix-Absatz, falls gepusht).

## Wichtig vor dem Live-Gang

- **Formular-Domain:** Im Embed-Link in `datenrettung.html` steht `lead_website=https://www.datenphoenix.de`. Prüfe im Datenphoenix-Partnerportal, ob dort deine Domain (k-s-com.de) hinterlegt werden soll.
- **Datenphoenix-Firmenname:** In `datenschutz.html` wird „Datenphoenix (DATA REVERSE® Datenrettung)" genannt — mit dem echten Impressum des Anbieters abgleichen.
- **GitHub:** Wenn du die Änderungen auch im Repo haben willst, die Dateien zusätzlich in dein VSC-Projekt kopieren und pushen.
