## Erstes Mockup
![image](https://github.com/user-attachments/assets/149b16b4-ef2b-476e-8a33-6baaa93808b4)

## Aufbau

### Welcome - Einstiegsbild mit Verlinkungen und Erläuterungen

![image](https://github.com/user-attachments/assets/18728d26-d6c8-4663-824b-dce80c7c0e85)

### RoadMap - Die Kartenansicht und Filteroptionen
- Heatmap mittels Mapbox-Plugin & Mapbox-API-Key
  - Suche nach Orten
  - Live-Verkehrssituation
  - Radius: Dicke der Einzeichnung pro Datenpunkt
  - Intensity: wie rot ein Datenpunkt sein soll
- Filterdimensionen
  - Zeitlich
    - Jahre
    - Monate
    - Stunden, Tageszeit
  - Straßenzustand
  - Unfallfolge
- Weitere Infos
  - Anzahl der Treffer
  - Anteile der Beteiligten Verkehrsteilnehmer

![image](https://github.com/user-attachments/assets/2c9779aa-ca86-4f79-94cb-982d21acb3b1)

### CitySearch - Die Suche für Städte mit einigen Kennzahlen und Darstellung
- Suche nach Kreis/Kreisfreier Stadt/Stadtstaat
- Trefferunfälle nach Verkehrsteilnehmer
- Trefferunfälle nach Unfallart
- Weitere Daten für Treffer
  - Anzahl Unfälle in der Nacht
  - Anzahl der wetterbedingten Unfälle
  - Angefahrene Menschen
  - Verkehrstote

![image](https://github.com/user-attachments/assets/d4d9432e-167a-4232-94f7-2aaf7250cef2)

### DaytimeGraph - einige Metriken und Graphen zum Zeitpunkt des Unfalls
- Graph zeigt Anzahl der Unfälle nach Uhrzeit an
  - Gruppiert nach Verkehrsteilnehmer
  - Skalierbar, sodass Details erkennbar sind
  - Stundenbereich ist auswählbar
- Anteil der Unfälle nach Tageszeitpunkt

![image](https://github.com/user-attachments/assets/5dc07a66-bfa9-4d94-89e2-6dc2c600cbc8)

### WeatherGraph - einige Metriken und Graphen zum Wetter des Unfallzeitpunkts
- Anteil der Verkehrsteilnehmer nach Wetterbedingung
  - Skalierbar
- Anzahl der Unfälle nach Durchschnittstemperatur des Monats

![image](https://github.com/user-attachments/assets/40ae9824-e4bb-4ffc-8ba4-fa2507fe7254)

### SafetyGraph - einige Metriken auf Fragen bezogen zur Sicherheit von Städten, Unfallhäufigkeiten, Folgen und Ursachen von Unfällen
- Anzahl und Anteil der Unfälle der Städte/Kreisfreier Städte/Stadtstaaten
- Verteilung der Unfallfolgen
  - leichte Verletzungen
  - schwere Verletzungen
  - Tod
- Veränderung der Verkehrstoten nach Jahr

![image](https://github.com/user-attachments/assets/cd2717b9-06e7-4abe-a162-df156f510321)

### Chat - ggf. noch ein Chat um mit den Daten zu interagieren (optional nach Aufwand)
- Erstellen von Synonymen für die jeweiligen Tabellen und Bezeichnungen
- Training des Q&A-Modells 
- Leider alles auf englisch

### Visualisierung Heatmap

- Suche nach passendem Add-on -> Hauptmerkmale sollen eine schöne und verständliche Darstellung sein
- Passendes Add-on gefunden
- Anpassung der Daten

### Darstellung der Informationen

- Arbeit innerhalb des Dashboards
- Anzeigen der Meta-Informationen
  - Unfallart
  -> Tageszeit
  -> Straßenverhältnisse
- Einbindung visueller Felder (bessere Veranschaulichung der Informationen)
- Ausprobieren verschiedener Kombinationen von Metriken, um die für uns optimal passende herauszufiltern