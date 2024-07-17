Der nächste Punkt war der Auswahl der Architektur, wobei wir uns als erstes etwas uneinig waren. Wir konnten uns nicht festlegen auf Power BI oder eine Web-App-Darstellung. Aufgrund der Meinungsverschiedenheiten haben wir erstmal in beide Richtungen geforscht und uns etwas aufgeteilt.

- Welche Technologie? Power BI oder Eigenentwicklung (Flask,Grafana,Pandas, Plotlib etc)


Das nächste Problem kam auf uns zu: Die Datenbeschaffung. Es gab meist nur Gesamtdaten ohne örtlichen Bezug. Nach langer Suche und Durchforstung vieler Datenbanken, haben wir endlich die passenden Daten gefunden. Diese Daten mussten nun entpseudonymisiert werden (siehe beiliegende PDF).

Die Daten wurden anschließend mit allen geteilt und die Experimentierphase fing nun an. Luis und Leon versuchten sich mit Power BI und Gökhan schaute was mit einer eigenen Web-App möglich ist. Nachdem Gökhan sich dort ein wenig versucht hatte und wir gemeinsam nochmal validiert haben, kamen wir zu dem Schluss, dass uns für eine eigene Web-App das Know-how und auch die Zeit fehlt. Zwar hatten einige schon Erfahrungen mit Python, aber bspw. nicht mit grafana, pandas, potlib oder auch mapbox.

Nun fingen wir also alle 3 an uns mit Power-BI auseinanderzusetzen und probierten uns alle ein wenig rum. Zwischendurch brainstormten wir immer wieder, um noch weitere mögliche interessante Datenpunkte zu erschließen.

Als nächstes waren wir auf der Suche nach einem Add-on für Power-BI, welches Heatmaps schön und verständlich erstellen kann. Als wir dieses Tool gefunden hatten, mussten als nächstes die Daten daran angepasst werden.

Im nächsten Schritt wurden Schieberegler erstellt, welche der Datenkontrolle und Filtermöglichkeiten dienen. Zudem galt es die Intensität der Heatmap einstellbar zu machen, um die Leitfrage beantworten zu können, welches die "gefährlichste Straße" bzw. der "gefährlichste Verkehrspunkt" Deutschlands ist.

Nun galt es wieder der Arbeit innerhalb des Dashboards. Das Anzeigen einiger Meta-Informationen, wie zum Beispiel Unfallart, Tageszeit und Straßenverhältnisse wurden eingepflegt. Des Weiteren wurden visuelle Felder eingebaut, um die Informationen besser zu veranschaulichen. Zwischendurch probierten wir verschiedene Kombinationen von Metriken aus, um die für uns optimal passende herauszufiltern.

Letztlich wurde die Detailseite mit Suchfunktion für Städte eingefügt. Dort kann man sich Informationen zu z.B. seiner Stadt anzeigen lassen.