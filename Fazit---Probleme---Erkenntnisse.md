## Brainstorming: mögliche Themen für das Dashboard

- Welches Thema? Politik, Migration, Verkehr, Fußball, Autos, Gesellschaftliche Themen, Diskutable Themen

## Unsere Roadmap/Meilensteine zu Beginn des Projekts 

- Brainstorming über das Thema des Projekts
- Kick-Off und Debatte über gewählte Technologien und Entscheidung über verwendete Technologien
- Installation PowerBI, Erstellung Git-Repo, Erstellung Discord, Erstellung OneDrive-Ordner
- Fertige Struktur für den Aufbau des Power-BI Dashboards und mögliche Metriken
- Vollständige Datenkonsolidierung, Datentransformation & Datenbereinigung
- Implementierung des Dashboards
- Abschließen der Dokumentation
- Abschließen der Präsentation

## Projektsteuerung

- Gesteuert wurde das Projekt primär über Discord, mithilfe eines agilen Kanban-Boards in GitHub Projects.
- Sprint-Meetings wurden in Discord veranstaltet, um gewisse Aufgabenpakete abzuarbeiten
- Die Projektorganisation bestand aus 2 Teams:
1. Implementierung & Projektleitung - Gökhan
2. Brainstorming, Dokumentation & sonstiges Projektmanagement - Leon & Luis

Über Besprechungen und Kanban haben wir uns gegenseitig auf dem neuesten Stand gehalten. Da Gökhan der einzige mit Power BI ist, hat dieser primär an den Daten und dem Aufbau des Dashboards gearbeitet, wobei Leon & Luis dazu Input gegeben haben, sich Metriken ausgedacht haben und währenddessen alles dokumentiert haben.

## Kick-Off

Als wir uns einig waren, welches Thema wir behandeln und welche Daten wir verarbeiten, konnte es mit der Informationsbeschaffung losgehen. Wir haben als erstes nach Daten-Repositories gesucht und (in Google und mithilfe von AI) nach APIs gesucht, die unsere Anforderungen erfüllt. Wir haben uns verschiedene offizielle Datenbank angeschaut und durchsucht. Als wir die richtige Datenbank für unser Vorhaben gefunden haben, machten wir uns Gedanken über das weitere Vorgehen und erstellten eine Grobplanung:
- Wie wollen wir die Daten darstellen?
- Was will man den anderen zeigen?
- Welche Fragen möchte man mit der Darstellung beantworten?
- Welches „Wow“ möchte man beim Publikum auslösen?
- usw.

## Herausforderungen

### Datenbeschaffung
- Suche nach APIs und Daten-Respositories per Google und AI
- verschiedene, teils schlecht dokumentierte Quellen gefunden
- meist nur Gesamtdaten ohne örtlichen Bezug
- passende Daten gefunden, aber Entpseudonomisierung und Vereinheitlichung nötig
### Gemeindecode-Problem
- Format nicht in allen Tabellen gleich
- Zusammensetzung des Codes musste verstanden werden
- Langsamer Fortschritt wegen Wartezeiten
- Letztlich Kreiscodes verwendet
### Datenmenge bzw. Datengröße
- knapp 1 Million Datensätze
- zwischenzeitliche Umwandlung zwischen .xlsx und .csv
  - .xlsx besser zum arbeiten in Excel
  - .csv kompakter und schneller
  - auch für Konvertierung Wartezeiten
### Zeitprobleme
- Klausurphase
- Unterschiedliche Arbeitszeiten -> Terminfindung schwierig
- lecker Bierchen