# Escape Run – einfache kostenlose Version

## Dateien

`index.html` ist die gesamte Escape-Run-Website.

`admin.html` erzeugt die acht Stationslinks.

## Funktionsweise

Jede Station bekommt einen QR-Code mit einem Link nach diesem Muster:

`https://DEINNAME.github.io/DEIN-REPOSITORY/?station=1`

Die Website speichert den aktuellen Laufstand lokal auf dem Smartphone.

Nach einer richtigen Eingabe wird die nächste Station genannt.

Die Gruppe läuft dorthin und scannt den dortigen QR-Code.

Am Ende erscheint eine Ergebnisübersicht mit einem Button zum Kopieren oder Teilen.

## Unterschiedliche Starts

Jede Gruppe scannt zu Beginn einen anderen Stations-QR-Code.

Beispiel:

Gruppe A startet mit `?station=1`.

Gruppe B startet mit `?station=3`.

Gruppe C startet mit `?station=5`.

Die Website setzt den Rundkurs automatisch fort, bis alle acht Stationen absolviert wurden.

## Kontrollcodes

Die aktuell hinterlegten Lösungen sind:

1. Sportplatz: 42
2. Tennisplätze: stern
3. Beachvolleyball: sprung
4. Soccerfeld: 47
5. Hinter dem Gebäude: blau
6. Wurfplatz: puls
7. Waldstück: wal
8. Foyer: 86

## GitHub Pages

1. Neues öffentliches Repository erstellen.
2. `index.html`, `admin.html` und `README.md` hochladen.
3. Unter Settings > Pages auswählen:
   Deploy from a branch
   Branch: main
   Folder: / (root)
4. Website-Adresse kopieren.
5. `admin.html` über die GitHub-Pages-Adresse öffnen.
6. Die acht Links in QR-Codes umwandeln.

## Ergebnisabgabe

Am Ende tippt die Gruppe auf `Ergebnis kopieren`.

Der erzeugte Text kann anschließend in ein einfaches Google-Formular, in Moodle, per Mail oder in einen Seminar-Chat eingefügt werden.

Es ist keine Google-API und kein Apps Script erforderlich.
