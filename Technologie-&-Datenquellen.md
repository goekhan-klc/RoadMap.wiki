- in google nach apis gesucht
- offiziele datenbanken durchsucht
- architektur ausgewählt ( dort waren wir uns unschlüssig ) in zwei richtungen geforscht ( power bi & eigene web app )
- probleme mit der datenbeschaffung ( da es nur gesamtdaten ohne örtlichen bezug gab )
- nach langer suche passende daten gefunden
- daten mit allen geteilt & experimentierphase begann
- für eine eigene web app mangelte das know how (erfahrung mit python, aber nicht mit grafana, pandas, plotlib, mapbox etc)
- anfänge mit power bi und experementierphase
- brainstorming für weitere mögliche datenpunkte
- suchen eines addons für powerbi für die erstellung von schönen heatmaps
- tool gefunden
- einfügen der daten in die map des dashboards
- anpassung der heatmap
- erstellen von beziehungen (Wetterdaten -> Unfalldaten / Entspeudonymisierte Daten -> Unfalldaten)
- erstellen von reglern für die datenschnittkontrolle und filtermöglichkeiten
- next steps: intensität der heatmap einstellbar machen, um leitfrage zu beantworten: "gefährlichste Straße, bessergesagt gefährlichster Verkehrspunkt deutschlands"
- Fokus ist jetzt: Matching von Gemeindeschlüssel an Städte, um eine zweite Detailseite anzuzeigen, in welcher man deutlich mehr informtionen, besonders auf einen bestimmten Ort anzeigen kann
- Dazu müssen wir herausfinden, wie der gemeindeschlüssel funktioniert, da diese sich teilweise unterscheiden von tabelle zu tabelle
- ebenfalls werden meta-infos wie unfallart, tageszeit und straßenverhältnisse im dashboard angezeigt
- notwendige visuelle felder wurden eingebaut
- verschiedene kombinationen von metriken ausprobiert
- Detailseite mit suchfunktion für städte eingefügt, dort kann man sich infos zu seiner stadt z.b. anzeigen lassen

-------------
- https://de.statista.com/statistik/daten/studie/1061153/umfrage/mittlere-temperaturen-in-deutschland-nach-jahreszeiten/

- https://unfallatlas.statistikportal.de/

- https://www.regionalstatistik.de/genesis/online?operation=abruftabelleBearbeiten&levelindex=0&levelid=1718363043189&auswahloperation=abruftabelleAuspraegungAuswaehlen&auswahlverzeichnis=ordnungsstruktur&auswahlziel=werteabruf&code=11111-01-01-5&auswahltext=&werteabruf=Werteabruf#abreadcrumb

- https://www.statistikportal.de/de/gemeindeverzeichnis

- https://datengui.de/statistik-erklaert/ags