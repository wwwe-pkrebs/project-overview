# Projekt-Übersicht

Projekte, Arbeitszeit und Auswertung im wwwe-Design. Die Seite selbst enthält **keine Daten** – alles liegt in deiner JSON-Datei in OneDrive.

## Einrichten auf GitHub Pages (einmalig, ca. 5 Minuten, ohne Git)

1. Auf github.com einloggen → oben rechts **+** → **New repository**.
2. Name z. B. `projekt-uebersicht`, Sichtbarkeit **Public** (GitHub Pages ist im kostenlosen Plan nur für öffentliche Repositories verfügbar – unbedenklich, weil hier keine Daten drin sind). **Create repository**.
3. Auf der leeren Repo-Seite **uploading an existing file** klicken und **alle Dateien aus diesem Ordner** hineinziehen (`index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `README.md`). **Commit changes**.
   **Wichtig:** Niemals die `projekt-uebersicht.json` hochladen.
4. Im Repo **Settings → Pages** → unter *Build and deployment* bei *Source* **Deploy from a branch**, Branch **main** und Ordner **/ (root)** wählen → **Save**.
5. Nach 1–2 Minuten steht oben auf derselben Seite die Adresse, z. B. `https://DEIN-NAME.github.io/projekt-uebersicht/`.

## Auf jedem PC (Home und Office)

1. Die Adresse in Chrome öffnen.
2. Im Fenster **„Vorhandene Datei öffnen“** die `projekt-uebersicht.json` aus OneDrive wählen. (Die neue Adresse ist für Chrome eine neue Seite, deshalb einmal pro PC.)
3. Oben **„Als App installieren“** klicken (oder das Installieren-Symbol rechts in der Adressleiste). Die Übersicht startet dann als eigenes Fenster aus Startmenü/Taskleiste – ohne Tab-Gruppe.
4. Fragt Chrome nach dem Zugriff auf die Datei, **„Bei jedem Besuch zulassen“** wählen.

Die alte lokale HTML-Datei und das Lesezeichen/den Tab darauf danach nicht mehr verwenden.

## Updates

Neue Version = `index.html` im Repository ersetzen (Datei öffnen → Stift-Symbol oder per Upload überschreiben → Commit). Die App lädt beim nächsten Start die neue Version und zeigt „Neue Version verfügbar“.

## Gut zu wissen

- Läuft in Chrome und Edge (Speicherdatei braucht die File System Access API).
- Offline startet die App aus dem Zwischenspeicher; gespeichert wird weiter in die OneDrive-Datei.
- Wurde die Datei am anderen PC geändert, fragt die App, welcher Stand gelten soll.
