# Strichliste

Verwaltung der Büro-Strichlisten (Kaffee, Twix, Getränke …): erfassen, abrechnen, 2 Papierlisten drucken, Scoreboard. Läuft als Web-App (PWA) komplett lokal im Browser, kein Server, kein Login, keine Daten im Netz.

## Auf dem iPhone installieren
1. Seite in **Safari** öffnen (Adresse siehe unten, kein Konto nötig).
2. Teilen → **Zum Home-Bildschirm** → Hinzufügen.
3. App **vom Home-Bildschirm aus** öffnen und erst dort Daten anlegen. Die installierte App hat unter iOS einen eigenen Speicher, getrennt vom Safari-Tab.
4. Regelmäßig **Verwalten → Backup sichern** (Teilen → In Dateien sichern).

Wichtig: App-Icon löschen oder „Websitedaten löschen“ entfernt alle Daten. Backup-Datei vorher sichern. Wiederherstellen: Verwalten → Import.

## Aktualisieren
Neue Version hochladen → das Gerät lädt sie beim nächsten Start mit Internet, ein Hinweis erscheint. App einmal komplett schließen und neu öffnen.

## Veröffentlichen (GitHub Pages)
Repo → Settings → Pages → Branch `main`, Ordner `/ (root)`. Adresse: `https://<benutzer>.github.io/<repo>/`
Nur die Programmdateien liegen öffentlich im Repo, nie Daten.

## Entwicklung
Keine Build-Schritte. Dateien: `index.html` (gesamte App), `sw.js` (Offline-Cache), `manifest.webmanifest`, `icons/`.
Lokal testen: `python3 -m http.server 8000` → http://localhost:8000
Bei jeder Änderung `VERSION` in `index.html` und `V` in `sw.js` hochzählen, sonst bekommen Geräte kein Update.
Anforderungen und Roadmap: `SPEC.md`, Arbeitsregeln für Claude Code: `CLAUDE.md`.

## Windows-PC / Firefox
Seite normal im Browser öffnen. Die Daten liegen automatisch im Browserspeicher dieses Browsers/Profils (kein Server, kein Login). Unter Verwalten ganz unten zeigt die **Speicher-Diagnose**, was gespeichert ist. Backup über „Kopieren“ (Verwalten oder roter Hinweis).
Sicherung: Verwalten → **Backup kopieren** (Text in die Zwischenablage, dann in Editor/Mail einfügen und speichern) oder der rote Hinweis oben nach 7 Tagen. Wiederherstellen: Verwalten → **Import (Text)**. Es gibt bewusst keinen Datei-Export, weil Downloads in der Firmenumgebung gesperrt sind.


## Guthaben, Bonus, Nachtragen
Im Personen-Dialog: „Altstand nachtragen“ = bisherige Produkte (Anzahl) und/oder bisheriger Geldbetrag auf das gewählte Datum. Datum ändern = alte Striche nachtragen; „Guthaben buchen“ = Einzahlung (Guthaben). Kaffee-Bonus (Standard 200 Stück → 10 €) unter Verwalten einstellbar, wird automatisch als Guthaben gebucht.

## Datei-Speicher (Chrome/Edge)
Backup nur noch über den Datei-Speicher (Import/Kopieren/Diagnose entfernt). Unter Verwalten → Datei-Speicher: „Neue Datei anlegen“ (`strichliste-daten.json`, am besten im selben Ordner wie die HTML-Datei). Danach wird bei jeder Änderung geschrieben. Nach jedem Browser-Neustart einmal „Wieder verbinden“ bzw. ein Klick + Erlauben. Eine vorhandene Datei wird nie blind überschrieben (neuerer Stand gewinnt, unlesbare Datei bleibt unangetastet). Firefox kann das nicht – dort weiter „Kopieren“/Import (Text).

## 2.3.0
Dienstgrad Vzlt korrigiert · Matrix zeigt offene Striche (editierbar, volle Breite) · gleicher Tag/anderer Preis wird nie zusammengeführt (Preis-Snapshot) · Liste 1: Spalte „Gesamt offen“ (alle Listen), Kaffee breiter · Scoreboard: Urkunde Platz 1 + Gesamtübersicht · Altstand je Person sichtbar und editierbar.
