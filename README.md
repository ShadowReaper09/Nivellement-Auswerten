# Nivellement-Auswertung

Auswertung eines geometrischen Nivellements (Rück-, Zwischen-, Vorblicke) mit Schlussfehler, Verbesserung,
Visurhöhen und Höhenprofil. Läuft komplett im Browser und als installierbare Web-App auf dem Handy – auch offline.

**App öffnen:** https://shadowreaper09.github.io/Nivellement-Auswerten/

## Auf dem Handy installieren

- **iPhone/iPad (Safari):** Seite öffnen → Teilen-Symbol → „Zum Home-Bildschirm“.
- **Android (Chrome):** Seite öffnen → Button „App installieren“ oder Menü ⋮ → „App installieren“.

Nach dem ersten Öffnen funktioniert die App ohne Internet. Eingaben bleiben auf dem Gerät gespeichert.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die komplette App |
| `manifest.webmanifest` | Name, Icons, Startverhalten der installierten App |
| `sw.js` | Service Worker für den Offline-Betrieb – bei Änderungen `VERSION` erhöhen |
| `icons/` | App-Icons |
| `Nivellement.html` | Weiterleitung von der alten Adresse |

CSV, TXT und PDF werden am iPhone über das Teilen-Menü gespeichert („In Dateien sichern“), auf Android und am PC als Download.
