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

## genutzte APIs

- https://www.destatis.de/DE/Themen/Gesellschaft-Umwelt/Verkehrsunfaelle/_inhalt.html
- https://www-genesis.destatis.de/genesis/online?sequenz=statistikTabellen&selectionname=46241#abreadcrumb
- https://www-genesis.destatis.de/genesis//online?operation=table&code=46241-0006&bypass=true&levelindex=0&levelid=1718349020886#abreadcrumb
- https://unfallatlas.statistikportal.de/

## Transformation
- txt und csv Format -> Vereinheitlichung
- Datentypen harmonisiert
- Teils unterschiedliche Strukturen der Jahre vereinheitlicht

## Konsolidierung
- Pseudonymisierte Daten (z.B. Unfallkategorie als Zahl), durch Hilfstabellen "entschlüsselt"
- Daten aller Jahre in einer Datei zusammengefasst (2018-2022)
  - Aufgrund der hohen Datenmenge lange Wartezeiten bei Excel
- Im Dashboard: Relation der Unfalldaten zu Wetterdaten
- Große Datenmenge für 2023 zwischenzeitlich dazugekommen, aufgenommen
- Excel-Fehler wegen Dateigröße -> Jahre 2018, 2019 entfernt

### Problem Gemeindeschlüssel
![image](https://github.com/user-attachments/assets/ab3549a1-3c1e-46b2-87b3-c7707402a7bd)
- Problem: Stadt nicht angegeben, nur Bundesländer, Regierungsbezirke, kreise und gemeinden
- Gemeindeschlüssel besteht aus Bundesländer, Regierungsbezirke, kreise und gemeinden
- "Standardmetrik"
  - Tabelle für Zuordnungen schon vorhanden
  - daher auf Herunterbruch bis auf Gemeindeebene gehofft
- Probleme:
  - Format nicht in allen Tabellen gleich
  - letztlich ca. 6 Mio. Transformationen für das Matching
  - sehr lange Wartezeiten in Excel
  - aufwendiger Umbau der Tabellenstrukturen
- letztlich Umstieg auf Kreiscodes aufgrund der Komplexität
  - recht wenig Transformationsaufwand und Herunterbruch auf Kreisebene

## Entscheidungen
- Welche Datenquelle? Statistikportal der Länder oder Statistisches Bundesamt? Datenqualität?
- Excel oder CSV? CSV Dateien hatten eingeschränkte transfomationsmöglichkeiten, Excel-Dateien aber sehr große Dateigrößen, daher CSV (Ausgangsformat) -> Excel (Konsolidieren & Transformieren)-> CSV (Größe & Rechenaufwand reduzieren)
- Datenbank oder Datei? Ausgangsformat waren CSV-Dateien, daher wäre es sinnlos gewesen, über eine Millionen Einträge in eine Datenbank zu friemeln. natürlich wären Datebankoperationen, z.b. in SQL entspannter und kontrollierter gewesen, aber letztlich konnte man in Excel auch ganz gut experimentieren