# Klick-Anzeige

Zwei kleine Webseiten: Auf der einen Seite ist ein großer Button. Ein Klick darauf wird auf der anderen Seite angezeigt – mit Datum und Uhrzeit in deutscher Zeit (Europe/Berlin).

## Links

- Button-Seite: https://oriyelliocti.github.io/klick-anzeige/button/
- Anzeige-Seite: https://oriyelliocti.github.io/klick-anzeige/anzeige/
- Übersicht: https://oriyelliocti.github.io/klick-anzeige/

## Wie es funktioniert

GitHub Pages kann nur statische Dateien ausliefern. Deshalb gibt es keinen eigenen Server. Beide Seiten sprechen stattdessen mit einem öffentlichen, kostenlosen JSON-Speicher:

- Dienst: [restful-api.dev](https://restful-api.dev/) (öffentliche Demo-API, kostenlos, ohne Anmeldung, mit CORS)
- Objekt: `https://api.restful-api.dev/objects/ff808181a2289a8e01a2c86b23a05555`
- Feld im Objekt: `data.v`

Ablauf:

1. **Button-Seite** (`button/index.html`): Ein Klick liest den aktuellen Stand aus dem Speicher, hängt den neuen Zeitpunkt (Unix-Sekunden) an und schreibt den neuen Stand mit `PUT` zurück. Danach liest sie den Stand erneut und zeigt den Klick nur an, wenn er wirklich angekommen ist. Bei einem Fehler versucht sie es bis zu 3-mal.
2. **Anzeige-Seite** (`anzeige/index.html`): Sie liest den Stand alle 1,5 Sekunden neu und zeigt großen den letzten Klick sowie darunter die letzten Klicks (neueste zuerst, mit Nummer). Vor dem ersten Klick steht dort „Noch kein Klick“.
3. **Speicherformat**: `<Gesamtzahl>-<Zeit1>_<Zeit2>_...`. Die Zeiten sind Unix-Sekunden in Basis 36, neueste zuerst. Gespeichert werden die letzten 20 Klicks. Die Umrechnung in Datum und Uhrzeit (Europe/Berlin) macht der Browser der Anzeige-Seite.

Es gibt keine geheimen Schlüssel im Code. Die Objekt-ID ist eine öffentliche Kennung, und der Speicher erlaubt Lesen und Schreiben ohne Anmeldung. Jeder, der die Seiten-Adresse kennt, kann lesen und klicken. Deshalb keine vertraulichen Daten dort ablegen.

## Grenzen

- Der Speicher ist ein kostenloser Fremddienst. Er kann Daten nach einiger Zeit zurücksetzen oder kurz nicht erreichbar sein. Der aktuelle Klick kommt im Normalfall trotzdem an, weil die Button-Seite es mehrfach versucht und das Ergebnis prüft.
- Die Liste zeigt höchstens die letzten 20 Klicks. Sie kann bei gleichzeitigen Klicks von mehreren Geräten einen Klick verlieren.
- Wer das Objekt von außen ändert oder löscht, kann die Anzeige verändern oder lahmlegen. Danach hilft es, ein neues Objekt anzulegen und die Objekt-ID in beiden Seiten zu ersetzen.

## Dateien

- `index.html` – Übersicht mit Links zu beiden Seiten
- `button/index.html` – Button-Seite
- `anzeige/index.html` – Anzeige-Seite
- `.nojekyll` – verhindert, dass GitHub Pages Dateien mit Jekyll verarbeitet

## Lokale Fassung (nicht Teil von GitHub Pages)

Auf dem Laptop gibt es zusätzlich eine lokale Fassung mit eigenem Node-Server auf Port 8920 (`/button` und `/anzeige`). Sie liegt im Ordner `klick-anzeige/` und läuft als systemd-User-Dienst `klick-anzeige.service`. Die GitHub-Pages-Fassung braucht diesen Dienst nicht.

## Änderungen veröffentlichen

Dateien im Repo `OriYelliOcti/klick-anzeige` ändern. GitHub Pages baut die Seiten danach automatisch neu (Branch `main`, Ordner `/`).
