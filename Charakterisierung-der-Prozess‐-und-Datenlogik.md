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

-------------

Anschließend folgte die Konsolidierung aller Daten aus allen Jahren mit der Harmonisierung der Datentypen. Bspw. wurden die Datenbank-Spalten aus 2018 mit denen aus 2022 zusammengeführt. Als die Daten fertig aufbereitet und angepasst waren, konnten diese in die Map des Dashboards eingefügt werden. Daraufhin wurde die Heatmap angepasst und Beziehungen wurden erstellt. Zum Beispiel wurden die Wetterdaten in Beziehung zu den Unfalldaten gesetzt, um festzustellen, ob bspw. es bei schlechtem Wetter mehr Unfälle gibt, usw.

Nun lag der Fokus auf dem Matching der Gemeindeschlüssel an die Städte. Dies verfolgt den Zweck eine 2. Detailseite anzulegen, in welcher man deutlich mehr Informationen, besonders auf einen bestimmten Ort anzeigen kann. Dazu mussten wir zunächst einmal herausfinden, wie der Gemeindeschlüssel überhaupt funktioniert. Dies war anfänglich etwas komplizierter als gedacht, da diese sich teilweise von Tabelle zu Tabelle unterschieden. Als die Lösung gefunden war, war erst Einiges an Transformation notwendig, um den Pattern der Gemeindeschlüssel mit der Datenbank der Gemeinden zu matchen. Es waren insgesamt ca. 6 Millionen(!) Änderungen notwendig. Dies musste in Teilstücken geschehen (6*1 Millionen Einträge) und war verbunden mit sehr langen Wartezeiten in Excel. Um den Anforderungen aller Bundesländer zu entsprechen, war ein aufwendiger Umbau der Tabellenstrukturen von Nöten.

Da die Gemeindeschlüssel eine zu hohe Komplexität und zu hohen Aufwand mit sich brachten, musste eine andere Lösung her. Nach Absprache und kurzem Brainstorming hatten wir unseren Workaround: Kreis-Codes anstatt Gemeindeschlüssel. Diese wurden mit der Unfalltabelle verbunden und führten zu einer deutlichen Komplexitätsreduktion. Nach Überarbeitung der benötigten Daten wurde nun der Kreis-Code fertiggestellt. Dieser besteht aus dem Bundesland-Code, dem Regierungsbezirk-Code und dem Kreis-Code: 

![image](https://github.com/user-attachments/assets/ab3549a1-3c1e-46b2-87b3-c7707402a7bd)

Inzwischen wurden auch die Unfalldaten für das Jahr 2023 veröffentlicht. Wir haben uns dazu entschlossen diese ebenfalls zu verwenden und noch nachträglich einzuarbeiten. Dafür mussten die Daten nun gleichermaßen transformiert und angeglichen werden, was ebenfalls ein aufwendiger Prozess war. Da mit dem Hinzufügen des letzten Jahres die Quantität der Daten weiter gestiegen ist und die Tabelle mittlerweile über 1,2 Millionen Einträge hatte, haben wir uns dazu entschieden die ältesten Jahre (2018 und 2019) aus Dimensionsgründen zu entfernen.