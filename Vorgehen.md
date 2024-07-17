Als wir uns einig waren, welches Thema wir behandeln und welche Daten wir verarbeiten, konnte es mit der Informationsbeschaffung losgehen. Wir haben als erstes nach Daten-Repositories gesucht und (in Google) nach APIs gesucht, die unsere Anforderungen erfüllt. Wir haben uns verschiedene offizielle Datenbank angeschaut und durchsucht. Als wir die richtige Datenbank für unser Vorhaben gefunden haben, machten wir uns Gedanken über das weitere Vorgehen und erstellten eine Grobplanung: 
- Wie wollen wir die Daten darstellen?
- Was will man den anderen zeigen?
- Welche Fragen möchte man mit der Darstellung beantworten?
- Welches „Wow“ möchte man beim Publikum auslösen?
- usw.

Diese Grobplanung und unsere Ergebnisse bis dato stellten wir beim nächsten Zusammenkommen vor. Dabei konnte uns Herr Kruse noch einige Tipps mitgeben und auch ein paar kleine Gedankengänge austauschen, was uns zu neuen Fragen geführt hat, die wir mit unserem Dashboard beantworten wollen. 

Der nächste Punkt war der Auswahl der Architektur, wobei wir uns als erstes etwas uneinig waren. Wir konnten uns nicht festlegen auf Power BI oder eine Web-App-Darstellung. Aufgrund der Meinungsverschiedenheiten haben wir erstmal in beide Richtungen geforscht und uns etwas aufgeteilt. 

Das nächste Problem kam auf uns zu: Die Datenbeschaffung. Es gab meist nur Gesamtdaten ohne örtlichen Bezug. Nach langer Suche und Durchforstung vieler Datenbanken, haben wir endlich die passenden Daten gefunden. Diese Daten mussten nun entpseudonymisiert werden (siehe beiliegende PDF). 

Die Daten wurden anschließend mit allen geteilt und die Experimentierphase fing nun an. Luis und Leon versuchten sich mit Power BI und Gökhan schaute was mit einer eigenen Web-App möglich ist. Nachdem Gökhan sich dort ein wenig versucht hatte und wir gemeinsam nochmal validiert haben, kamen wir zu dem Schluss, dass uns für eine eigene Web-App das Know-how und auch die Zeit fehlt. Zwar hatten einige schon Erfahrungen mit Python, aber bspw. nicht mit grafana, pandas, potlib oder auch mapbox. 

Nun fingen wir also alle 3 an uns mit Power-BI auseinanderzusetzen und probierten uns alle ein wenig rum. Zwischendurch brainstormten wir immer wieder, um noch weitere mögliche interessante Datenpunkte zu erschließen. 

Als nächstes waren wir auf der Suche nach einem Add-on für Power-BI, welches Heatmaps schön und verständlich erstellen kann. Als wir dieses Tool gefunden hatten, mussten als nächstes die Daten daran angepasst werden. Anschließend folgte die Konsolidierung aller Daten aus allen Jahren mit der Harmonisierung der Datentypen. Bspw. wurden die Datenbank-Spalten aus 2018 mit denen aus 2022 zusammengeführt. Als die Daten fertig aufbereitet und angepasst waren, konnten diese in die Map des Dashboards eingefügt werden. Daraufhin wurde die Heatmap angepasst und Beziehungen wurden erstellt. Zum Beispiel wurden die Wetterdaten in Beziehung zu den Unfalldaten gesetzt, um festzustellen, ob bspw. es bei schlechtem Wetter mehr Unfälle gibt, usw. 

Im nächsten Schritt wurden Schieberegler erstellt, welche der Datenkontrolle und Filtermöglichkeiten dienen. Zudem galt es die Intensität der Heatmap einstellbar zu machen, um die Leitfrage beantworten zu können, welches die "gefährlichste Straße" bzw. der "gefährlichste Verkehrspunkt" Deutschlands ist.

Nun lag der Fokus auf dem Matching der Gemeindeschlüssel an die Städte. Dies verfolgt den Zweck eine 2. Detailseite anzulegen, in welcher man deutlich mehr Informationen, besonders auf einen bestimmten Ort anzeigen kann. Dazu mussten wir zunächst einmal herausfinden, wie der Gemeindeschlüssel überhaupt funktioniert. Dies war anfänglich etwas komplizierter als gedacht, da diese sich teilweise von Tabelle zu Tabelle unterschieden. Als die Lösung gefunden war, war erst Einiges an Transformation notwendig, um den Pattern der Gemeindeschlüssel mit der Datenbank der Gemeinden zu matchen. Es waren insgesamt ca. 6 Millionen(!) Änderungen notwendig. Dies musste in Teilstücken geschehen (6*1 Millionen Einträge) und war verbunden mit sehr langen Wartezeiten in Excel.
Um den Anforderungen aller Bundesländer zu entsprechen, war ein aufwendiger Umbau der Tabellenstrukturen von Nöten. 

Da die Gemeindeschlüssel eine zu hohe Komplexität und zu hohen Aufwand mit sich brachten, musste eine andere Lösung her. Nach Absprache und kurzem Brainstorming hatten wir unseren Workaround: Kreis-Codes anstatt Gemeindeschlüssel. Diese wurden mit der Unfalltabelle verbunden und führten zu einer deutlichen Komplexitätsreduktion. Nach Überarbeitung der benötigten Daten wurde nun der Kreis-Code fertiggestellt. Dieser besteht aus dem Bundesland-Code, dem Regierungsbezirk-Code und dem Kreis-Code:
![image](https://github.com/user-attachments/assets/7590f941-85de-4683-ba55-a15e7630a833)

Inzwischen wurden auch die Unfalldaten für das Jahr 2023 veröffentlicht. Wir haben uns dazu entschlossen diese ebenfalls zu verwenden und noch nachträglich einzuarbeiten. Dafür mussten die Daten nun gleichermaßen transformiert und angeglichen werden, was ebenfalls ein aufwendiger Prozess war.
Da mit dem Hinzufügen des letzten Jahres die Quantität der Daten weiter gestiegen ist und die Tabelle mittlerweile über 1,2 Millionen Einträge hatte, haben wir uns dazu entschieden die ältesten Jahre (2018 und 2019) aus Dimensionsgründen zu entfernen.

Nun galt es wieder der Arbeit innerhalb des Dashboards. Das Anzeigen einiger Meta-Informationen, wie zum Beispiel Unfallart, Tageszeit und Straßenverhältnisse wurden eingepflegt. Des Weiteren wurden visuelle Felder eingebaut, um die Informationen besser zu veranschaulichen. Zwischendurch probierten wir verschiedene Kombinationen von Metriken aus, um die für uns optimal passende herauszufiltern.

Letztlich wurde die Detailseite mit Suchfunktion für Städte eingefügt. Dort kann man sich Informationen zu z.B. seiner Stadt anzeigen lassen.

Die größten Probleme während der Umsetzung waren Folgende:
- Transformation der Gemeindecodes, da diese umständlich aufgebaut sind
- Datenmenge bzw. Datengröße, daher wurde die Datei zum Schluss wieder in eine CSV-Datei umgewandelt und somit wurde die Dateigröße halbiert
- Zeitprobleme