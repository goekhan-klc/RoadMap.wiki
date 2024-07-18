## Datenquellen

- https://www.destatis.de/DE/Themen/Gesellschaft-Umwelt/Verkehrsunfaelle/_inhalt.html
- https://www-genesis.destatis.de/genesis/online?sequenz=statistikTabellen&selectionname=46241#abreadcrumb
- https://www-genesis.destatis.de/genesis//online?operation=table&code=46241-0006&bypass=true&levelindex=0&levelid=1718349020886#abreadcrumb
- https://unfallatlas.statistikportal.de/

## Datenstruktur
![image](https://github.com/user-attachments/assets/def706c7-4b78-4419-a8d2-915f0f046b2d)
- Ortsdaten
  - Geografische Koordinaten
  - Linref-Koordinaten (nicht von Power BI unterstützt)
  - Land-Code
  - Regierungsbezirk-Code
  - Kreis-Code
  - Gemeinde-Code
- Zeitdaten
  - Jahr
  - Monat
  - Stunde
  - Wochentag
  - (Kein Tag!)
- Unfallverhältnisse
  - Unfallart
  - Unfalltyp1 (Unterschied zu Unfallart?)
  - Lichtverhältnisse
  - Straßenzustand
- Unfallteilnehmen
  - true-false-Werte, weche Arten von Verkehrsteilnehmern beteiligt sind
- Gemeindeschlüssel -> Kreis-Schlüssel

## Konsolidierung
- Daten für die Jahr 2016-2023 sind verfügbar
- Daten wurden erst ab 2019 in allen Bundesländern gesammelt (davor nur teilweise und unvollständig)
- Excel hat ab 1,2 Millionen Zeilen Probleme bei der Verarbeitung gemeldet - daher wurde 2019 ebenfalls entfernt. Übrig blieben 2020-2023 (2023 war 2 Wochen vor Abgabe verfügbar, daher war es nicht von Anfang an dabei)
- Aufgrund der großen Datenmenge gab es teils lange Verarbeitungszeiten in Excel
- Letztlich war das Ergebnis eine große Tabelle mit Daten aus den Jahren 2020 bis 2023 

## Transformation
- Pseudonymisierte Daten übersetzen (z.B. Unfallkategorie von Zahl in Text), durch Hilfstabellen "entschlüsselt"
- Datentypen vereinheitlicht
- Differenzen der Tabellenstruktur zwischen den Jahren bereinigt
- Gemeindeschlüssel-Problem -> [> Das Gemeindeschlüssel-Problem](https://github.com/goekhan-klc/RoadMap/wiki/Charakterisierung-der-Prozess%E2%80%90-und-Datenlogik/_edit#das-gemeindeschl%C3%BCssel-problem)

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
(Beispiel: Ich suche nach Bocholt und erhalte dafür die Daten - nun suche ich nach Borken und merke, dass die Daten aus Bocholt fehlen, da Borken der Kreis von Bocholt ist)
![image](https://github.com/user-attachments/assets/ab3549a1-3c1e-46b2-87b3-c7707402a7bd)

- Das Ziel war also: über die Zusammenfassung des Gemeindeschlüssels auf eine fest Länge (Kreisebene) immer auf die Stadt oder den Kreis zu schließen.
  - Beschaffung einer Tabelle mit allen Gemeindeschüsseln
  - Kürzen der Schlüssel auf Kreisebene
  - Das selbe für die Schlüssel aus der Unfalltabelle: dort wurden ebenfalls die Schlüssel auf Kreiseben gekürzt

- Probleme:
  - Format nicht in allen Tabellen gleich (Unfall-Tabelle = Zahl; Gemeindeschlüssel-Tabelle = Text)
  - Letztlich wurden ca. 6 Millionen Einzeloperationen durchgeführt, um das Matching möglich zu machen
  - Teilweise sehr lange Wartezeiten in Excel, da das alles sehr rechenintensiv war
  - Größtes Problem: Ich musste eine Hilfsspalte anlegen, welche den Datentyp "Text" besaß, da ich die letzten 2 Ziffern des Gemeindeschlüssels kürzen wollte (geht nur als Text, da dort mit Zeichenketten gearbeitet wird). Als ich anschließend alles wieder als Zahl parsen wollte, hat Excel eine (mir unbekannte) Operation durchgeführt, in welcher quasi jede Zeile geparsed wurde (gemessen habe ich ca. 10 Sekunden für 100 Zeilen - sprich 33 Stunden Rechenzeit). Das war ein riesen Problem - doch nach langer Recherche fand ich heraus, dass Power BI diese Operation automatisch und in Echtzeit verarbeiten konnte. Daher konnte ich wie gewohnt fortfahren.

- Gemeindeverzeichnis
![image](https://github.com/goekhan-klc/RoadMap/assets/20610774/aa4107e4-b282-4ae3-ad71-d4c701101a28)

- Datenschnitt / Zuordnung zu Städten
![image](https://github.com/goekhan-klc/RoadMap/assets/20610774/b7f2acae-3afb-4984-b1b9-0f3125664de8)

## Entscheidungen bezüglich der Prozess- und Datenlogik
- Welche Datenquelle verwenden wir? Statistikportal der Länder oder Statistisches Bundesamt? Wie ist jeweils die Datenqualität?
- Excel oder CSV? CSV Dateien hatten eingeschränkte Transfomations-Möglichkeiten, Excel-Dateien aber sehr große Dateigrößen, daher CSV (Ausgangsformat) -> Excel (Konsolidieren & Transformieren) -> CSV (Größe & Rechenaufwand reduzieren)
- Datenbank oder Datei? Ausgangsformat waren CSV-Dateien, daher wäre es sinnlos gewesen, über eine Millionen Einträge in eine Datenbank zu friemeln. natürlich wären Datenbank-Operationen, z.B. in SQL angenehmer und kontrollierter gewesen, aber letztlich konnte man in Excel auch ganz gut experimentieren