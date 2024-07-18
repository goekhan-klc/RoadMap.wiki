## Datenquellen

- https://unfallatlas.statistikportal.de/
- https://www.regionalstatistik.de/genesis/online?operation=previous&levelindex=1&step=0&titel=Tabellenaufbau&levelid=1721326657863&levelid=1721326563837#astructure
- Eigene Tabelle gebaut (für die Temperaturen, Daten aus https://www.wetterkontor.de/)

## Datenstruktur
![image](https://github.com/user-attachments/assets/ee2cbb88-fc2e-431a-bddc-940a920b5007)
- Ortsdaten
  - Geografische Koordinaten
  - Land-Code
  - Regierungsbezirk-Code
  - Kreis-Code
  - Gemeinde-Code
- Zeitdaten
  - Jahr
  - Monat
  - Stunde
  - Wochentag
  - (Kein Tag oder genauere Zeitangaben!)
- Unfallverhältnisse
  - Unfallart (Art der Kollision, Unfallursache)
  - Lichtverhältnisse
  - Straßenzustand
  - Personenschaden
- Unfallteilnehmen
  - true-false-Werte, welche Arten von Verkehrsteilnehmern beteiligt sind
- Gemeindeschlüssel -> Kreis-Schlüssel

## Konsolidierung
- Daten für die Jahr 2016-2023 sind verfügbar
- Daten wurden erst ab 2019 in allen Bundesländern gesammelt (davor nur teilweise und unvollständig), daher 2016-2018 nicht verwendbar
- Excel hat ab 1,2 Millionen Zeilen Probleme bei der Verarbeitung gemeldet - daher wurde 2019 ebenfalls entfernt. 
- Übrig blieben 2020-2023 (2023 war 2 Wochen vor Abgabe verfügbar, daher war es nicht von Anfang an dabei)
- Aufgrund der großen Datenmenge gab es teils lange Verarbeitungszeiten in Excel
- Letztlich war das Ergebnis eine große Tabelle mit Daten aus den Jahren 2020 bis 2023 

## Transformation
- Übersetzung pseudonymisierter Daten (z.B. Unfallkategorie von Zahl in Text), durch Hilfstabellen "entschlüsselt"
- Teilweise Vereinheitlichung der Datentypen 
- Bereinigung der Differenzen der Tabellenstruktur zwischen den Jahren
- Gemeindeschlüssel-Problem --[> Das Gemeindeschlüssel-Problem](https://github.com/goekhan-klc/RoadMap/wiki/Charakterisierung-der-Prozess%E2%80%90-und-Datenlogik/_edit#das-gemeindeschl%C3%BCssel-problem)

## Datenlogik & Relationen
![image](https://github.com/user-attachments/assets/5c57bf1c-7aa9-4774-82f6-c6b74693e7b3)

- die P-ABC Tabellen sind jeweils die entpseudonymisierten Werte für die Unfallattribute
- das "Jahr" als einheitliche Vergleichsgrundlage zwischen den Sichten


## Das Gemeindeschlüssel-Problem
### Problem: 
- Stadt als Primärbeziehung zum Ort des Unfalls wurde nicht angegeben 
- nur Angabe über das Bundesland, den Regierungsbezirk, den Kreis und die Gemeinde, in welchem es geschehen ist
- Diese Angabe spiegelt quasi den "Gemeindeschlüssel", eine Identifikationsmöglichkeit für Orte auf Bundesebene 
- Zu weite Unterteilung, teilweise Suche auf Stadtteilebene -> viel zu fein
- Zusätzlich Verfälschung der Daten, da Daten aus den Kreisen nur über Gemeinden suchbar wären
  - (Beispiel: Ich suche nach Bocholt und erhalte dafür die Daten - nun suche ich nach Borken und merke, dass die Daten aus Bocholt fehlen, da Borken der Kreis von Bocholt ist)

### Aufbau Gemeindeschlüssel
![image](https://github.com/user-attachments/assets/ab3549a1-3c1e-46b2-87b3-c7707402a7bd)

- Das Ziel war also: über die Zusammenfassung des Gemeindeschlüssels auf eine fest Länge (Kreisebene), also immer auf die Stadt oder den Kreis zu schließen.
  - Beschaffung einer Tabelle mit allen Gemeindeschüsseln
  - Kürzen der Schlüssel auf Kreisebene
  - Das selbe für die Schlüssel aus der Unfalltabelle: dort wurden ebenfalls die Schlüssel auf Kreiseben gekürzt

- Probleme:
  - Format nicht in allen Tabellen gleich (Unfall-Tabelle = Zahl; Gemeindeschlüssel-Tabelle = Text)
  - Letztlich wurden ca. 6 Millionen Einzeloperationen durchgeführt, um das Matching möglich zu machen
  - Teilweise sehr lange Wartezeiten in Excel, da das alles sehr rechenintensiv war
  - Größtes Problem: Anlegen einer Hilfsspalte , welche den Datentyp "Text" besaß, da die letzten 2 Ziffern des Gemeindeschlüssels gekürzt werden mussten (geht nur als Text, da dort mit Zeichenketten gearbeitet wird). Als anschließend alles wieder als Zahl geparsed werden sollte, hat Excel eine (uns unbekannte) Operation durchgeführt, in welcher quasi jede Zeile geparsed wurde (gemessen wurden ca. 10 Sekunden für 100 Zeilen - sprich 33 Stunden Rechenzeit). Das war logischerweise ein riesen Problem - doch nach langer Recherche fanden wir heraus, dass Power-BI diese Operation automatisch und in Echtzeit verarbeiten konnte. Daher konnten wir letztendlich wie gewohnt fortfahren.

- Gemeindeverzeichnis
![image](https://github.com/goekhan-klc/RoadMap/assets/20610774/aa4107e4-b282-4ae3-ad71-d4c701101a28)

- Datenschnitt / Zuordnung zu Städten
![image](https://github.com/goekhan-klc/RoadMap/assets/20610774/b7f2acae-3afb-4984-b1b9-0f3125664de8)

## Entscheidungen bezüglich der Prozess- und Datenlogik
- Welche Datenquelle verwenden wir? 
  - Statistikportal der Länder oder Statistisches Bundesamt? 
  - Wie ist jeweils die Datenqualität?
- Excel oder CSV? 
  - CSV Dateien hatten eingeschränkte Transformationsmöglichkeiten, Excel-Dateien aber sehr große Dateigrößen, daher CSV (Ausgangsformat) -> Excel (Konsolidieren & Transformieren) -> CSV (Größe & Rechenaufwand reduzieren)
- Datenbank oder Datei? 
  - Ausgangsformat waren CSV-Dateien, daher wäre es sinnlos gewesen, über eine Millionen Einträge in eine Datenbank zu friemeln. Natürlich wären Datenbank-Operationen, z.B. in SQL angenehmer und kontrollierter gewesen, aber letztlich konnte man in Excel auch ganz gut experimentieren