## Erstes Mockup
![image](https://github.com/user-attachments/assets/149b16b4-ef2b-476e-8a33-6baaa93808b4)

## Aufbau

### Welcome - Einstiegsbild mit Verlinkungen und Erläuterungen

### RoadMap - Die Kartenansicht und Filteroptionen
- Heatmap mittels Mapbox-Plugin
  - Suche nach Orten
  - Live-Verkehrssituation
  - Radius: Dicke der Einziechnung pro Datenpunkt
  - Intesity: wie rot ein Datenpunkt sein soll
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

![image](https://github.com/user-attachments/assets/fa178258-4663-41ed-84b7-aca69d0a9135)

### CitySearch - Die Suche für Städte mit einigen Kennzahlen und Darstellung
- Suche nach Kreis/Kreisfreier Stadt/Stadtstaat
- Trefferunfälle nach Verkehrsteilnehmer
- Trefferunfälle nach Unfallart
- Weitere Daten für Treffer
  - Anzahl Unfälle in der Nacht
  - Anzahl der Wetterbedingten Unfälle
  - Angefahrene Menschen
  - Verkehrstote

![image](https://github.com/user-attachments/assets/86c490e9-cc40-4a04-97ee-d71c7524699c)

### DaytimeGraph - einige Metriken und grafen zum Zeitpunkt des Unfalls
- Graf zeigt Anzahl der Unfälle nach Uhrzeit an
  - Gruppiert nach Verkehrsteilnehmer
  - Skalierbar, sodass Details erkennbar sind
  - Stundenbereich auswählbar
- Anteil der Unfälle nach Tageszeitpunkt

![image](https://github.com/user-attachments/assets/37585460-994e-4d93-9a84-c78bf93480b5)

### WeatherGraph - einige Metriken und grafen zum Wetter des Unfallzeitpunkts
- Anteil der Verkehrsteilnehmer nach Wetterbedingung
  - Skalierbar
- Anzahl der Unfälle nach Durchschnittstemperatur des Monats

![image](https://github.com/user-attachments/assets/4ccef436-a6b3-40c2-96f5-73e3a6650061)

### SafetyGraph - einige Metriken zu Fragen bezogen zur Sicherheit von Städten, Unfallhäufigkeiten, Folgen und Ursachen von Unfällen
- Anzahl und Anteil der Unfälle der Städte/Kreisfreier Städte/Stadtstaaten
- Verteilung der Unfallfolgen
  - leichte Verletzungen
  - schwere Verletzungen
  - Tod
- Veränderung der Verkehrstoten nach Jahr

![image](https://github.com/user-attachments/assets/4a7a0a27-9d87-4666-95ab-c772d57dccb5)

### Chat - ggf. noch ein Chat um mit den Daten zu interagieren (optional nach aufwand)

___

## Map

### Heatmap mittels Mapbox-Element (/Plugin)

* Suche nach Orten

* Live-Verkehrssituation

* Radius: Dicke der Einziechnung pro Datenpunkt

* Intesity: wie rot ein Datenpunkt sein soll

### Filterdimensionen

* Zeitlich (Jahre, Monate, Wochentage, Stunden)
* Geographisch (Koordinaten, Städte über den Kreiscode [Eigenentwicklung])
* Unfallbeteiligte (Auto, LKW, Motorrad, Fahrrad, Fußgänger, Sonstige)
* Art und Folge (Tod, Schwerverletzt, Leichtverletzt)

### Weitere Infos


* Anzahl der ausgewählten Unfälle

* Durchschnittstemperatur nach Monat -> wie kalt/warm

* Straßenzustand

* Unfallfolge (Grad der Verletzungen)

## Details

* Anzahl Verkehrstote nach Art der Beteiligten

* Anzahl der Unfälle nach Ursache

* Anzahl der Unfälle nach Unfallart

* Anzahl Verkehrstote
