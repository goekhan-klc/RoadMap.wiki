* daten mussten entpseudonymisiert werden ( beiliegende pdf )
* konsolidierung aller Daten aus allen jahren mit harmonisierung der datentypen (db-spalten aus 2018 = db-spalten aus 2022
* erstellen von beziehungen (Wetterdaten -> Unfalldaten / Entspeudonymisierte Daten -> Unfalldaten)
* viel transformation notwendig um den pattern der gemeindeschlüssel mit der datenbank von gemeinden zu matchen
* etwa 6 millionen änerungen notwendig (6*1Mio einträge bearbeiten) verbunden mit langen wartezeiten in excel
* Aufwendiger umbau von tabellenstrukturen, um den anforderungen aller bundeslänger zu entsprechen (Normale, Berlin,Hamburg,Bremen etc)
* Verbindung von Kreis-Codes (eigenerfindung, bewusstes weglassen von gemeinden aufgrund von komplexitätsreduktion) an unfalltabelle
* Nach überarbeitung der benötigten daten wurde nun der Kreis-code fertig gestellt (Bundeslandcode+Regierungsbezirkcode+Kreiscode)
* Die Daten für das Jahr 2023 sind inzwischen veröffentlich, diese müssen nun ebenfalls transformiert und angeglichen werden, aufwendiger prozess
* die tabelle hat inzwischen über 1,2 millionen einträge, das jahr 2018 und 2019 wird aus dimensionierungsgründen entfernt
* Größte Probleme: transformation der gemeindecodes, da dieser ein wenig umständlich aufgebaut ist, die große menge an daten
* Datei wurde zum schluss wieder in eine csv umgewandeklt, damit wurde die dateigröße halbiert