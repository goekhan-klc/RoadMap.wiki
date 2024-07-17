Entscheidungsfindung im Laufe des Projektes:

- Welches Thema? Politik, Migation, Verkehr, Fußball, Autos, Gesellschaftliche Themen, Diskutable Themen
- Welche Technologie? Power BI oder Eigenentwicklung (Flask,Grafana,Pandas, Plotlib etc)
- Welche Datenquelle? Statistikportal der Länder oder Statistisches Bundesamt? Datenqualität?
- Excel oder CSV? CSV Dateien hatten eingeschränkte transfomationsmöglichkeiten, Excel-Dateien aber sehr große Dateigrößen, daher CSV (Ausgangsformat) -> Excel (Konsolidieren & Transformieren)-> CSV (Größe & Rechenaufwand reduzieren)
- Datenbank oder Datei? Ausgangsformat waren CSV-Dateien, daher wäre es sinnlos gewesen, über eine million einträge in eine datenbank zu friemeln. natürlich wären datebankoperationen, z.b. in sql entspannter und kontrollierter gewesen, aber letzlich konnte man in excel auch ganz gut experimentieren


Als wir uns einig waren, welches Thema wir behandeln und welche Daten wir verarbeiten, konnte es mit der Informationsbeschaffung losgehen. Wir haben als erstes nach Daten-Repositories gesucht und (in Google) nach APIs gesucht, die unsere Anforderungen erfüllt. Wir haben uns verschiedene offizielle Datenbank angeschaut und durchsucht. Als wir die richtige Datenbank für unser Vorhaben gefunden haben, machten wir uns Gedanken über das weitere Vorgehen und erstellten eine Grobplanung:
- Wie wollen wir die Daten darstellen?
- Was will man den anderen zeigen?
- Welche Fragen möchte man mit der Darstellung beantworten?
- Welches „Wow“ möchte man beim Publikum auslösen?
- usw.

___
- Gesteuert wurde das Projekt primär über Discord, mithilfe eines agilen Kanban-boards in GitHub Projects.
- Sprint-Meetings wurden in Discord veranstaltet, um gewisse Aufgabenpakete abzuarbeiten
- Die Projektorga bestand aus 2 Teams:
1. Implementierung & Projektleitung - Gökhan
2. Brainstorming, Dokumentation & sonstiges Projektmanagement - Leon & Luis


Über Besprechungen und Kanban haben wir uns gegenseitig auf dem neuesten Stand gehalten. Da Gökhan der einzige mit Power BI ist, hat dieser primär an den Daten und dem Aufbau des Dashboards gearbeitet, wobei Leon & Luis dazu Input gegeben haben, sich Metriken ausgedacht haben und währenddessen alles dokumentiert haben.