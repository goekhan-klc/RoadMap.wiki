- Power BI oder Eigenentwicklung (Flask,Grafana,Pandas, Plotlib etc)?
  - Eigenentwicklung bietet mehr Möglichkeiten, ist aber schwierig
  - in beide Richtungen geforscht: Gökhan Eigenentwicklung, Leon/Luis Power BI
  - für Eigenentwicklung fehlte know-how zu Technologien und Zeit
  -> Wahl fiel auf PowerBI mit Add-ons für Suche und Karte
- Daten als .csv
  - Bearbeitung hauptsächlich in Excel


Kommentar Luis: im Lastenheft steht:
"Visualisierung der technischen Systemarchitektur / technische Implementierungsentscheidungen (z. B. cloudbasierter Technologien, Implementierung in Docker Container, Web-Site
Implementierung)"
Unsere systemarchitektur: Power BI. Website kam mal in betracht. Der rest steht alles schon in [Charakterisierung der Prozess- und Datenlogik​](https://github.com/goekhan-klc/RoadMap/wiki/Charakterisierung-der-Prozess%E2%80%90-und-Datenlogik). Ich glaube nicht dass wir hier großartig was hinschreiben sollten. Zur historischen Entscheidungsfindung sollte hier nicht viel rein meiner meinung nach, das kommt alles komprimiert ins fazit.
----------
## Auswahl der Architektur

- Power BI oder Eigenentwicklung (Flask,Grafana,Pandas, Plotlib etc)? 
- zunächst in beide Richtungen aufgeteilt geforscht

## Datenbeschaffung

- Als erstes Problem, da meist nur Gesamtdaten ohne örtlichen Bezug
- Nach langer Suche und Durchforstung vieler Datenbanken, haben wir endlich die passenden Daten gefunden
- Entpseudonymisierung der Daten (siehe beiliegende PDF)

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

### Darstellung der Informationen

- Arbeit innerhalb des Dashboards
- Anzeigen der Meta-Informationen
- -> Unfallart
- -> Tageszeit
- -> Straßenverhältnisse
- Einbindung visueller Felder (bessere Veranschaulichung der Informationen)
- Ausprobieren verschiedener Kombinationen von Metriken, um die für uns optimal passende herauszufiltern

### Detailseite

- Erstellung Detailseite
- Einbindung Suchfunktion für Städte, um sich Informationen einer bestimmten Stadt anzeigen zu lassen