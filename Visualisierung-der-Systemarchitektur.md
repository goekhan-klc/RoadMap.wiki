## Auswahl der Architektur

- Welche Technologie? Power BI oder Eigenentwicklung (Flask,Grafana,Pandas, Plotlib etc) -> Da Meinungsverschiedenheiten erst einmal in beide Richtungen geforscht / Aufteilung

## Datenbeschaffung

- Als erstes Problem, da meist nur Gesamtdaten ohne örtlichen Bezug
- Nach langer Suche und Durchforstung vieler Datenbanken, haben wir endlich die passenden Daten gefunden
- Entpseudonymisierung der Daten (siehe beiliegende PDF

## Entscheidungsfindung

- Teilen der Daten und Beginn der "Experimentierphase"
- Luis/Leon Power-BI und Gökhan eigene Web-App

### Entscheidung

Nachdem Gökhan sich dort ein wenig versucht hatte und wir gemeinsam nochmal validiert haben, kamen wir zu dem Schluss, dass uns für eine eigene Web-App das Know-how und auch die Zeit fehlt. Zwar hatten einige schon Erfahrungen mit Python, aber bspw. nicht mit grafana, pandas, potlib oder auch mapbox.

## Arbeitsphase

- Alle setzten sich nun mit Power-BI auseinander
- Rumprobieren -> Was geht / Was geht nicht?
- Zwischenzeitliche Treffen / Brainstormings / Austausch -> Was klappt / Was klappt nicht?
-  Erschließung weiterer möglicher interessanter Datenpunkte

### Visualisierung Heatmap

- Suche nach passendem Add-on -> schöne und verständliche Darstellung Hauptmerkmale
- Passendes Add-on gefunden
- Anpassung der Daten

### Schieberegler

- Erstellung Schieberegler
- -> Datenkontrolle und Filtermöglichkeiten
- Einstellungsmöglichkeiten der Intensität der Heatmap
- -> Dadurch Beantwortung der Leitfrage "Was ist die gefährlichste Straße bzw. der gefährlichste Verkehrspunkt Deutschlands?" möglich


Nun galt es wieder der Arbeit innerhalb des Dashboards. Das Anzeigen einiger Meta-Informationen, wie zum Beispiel Unfallart, Tageszeit und Straßenverhältnisse wurden eingepflegt. Des Weiteren wurden visuelle Felder eingebaut, um die Informationen besser zu veranschaulichen. Zwischendurch probierten wir verschiedene Kombinationen von Metriken aus, um die für uns optimal passende herauszufiltern.

Letztlich wurde die Detailseite mit Suchfunktion für Städte eingefügt. Dort kann man sich Informationen zu z.B. seiner Stadt anzeigen lassen.