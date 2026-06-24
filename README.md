Spätfrostrisiko-Analyse — Wann ist sicheres Pflanzen möglich?

Statistische Analyse des optimalen Pflanzzeitpunkts auf Basis historischer 
DWD-Temperaturdaten für den Nordschwarzwald.


Fragestellung

Ab wann kann im Nordschwarzwald ohne Frostschäden ins Freiland gepflanzt 
werden? Auf Basis von ~30 Jahren Tagesminimaltemperaturen wird ein 
statistisch begründetes, sicheres Pflanzdatum ermittelt.


Ergebnis

Sicherheitsniveau  |  DOY  |  Datum      |  Empfehlung für
-----------------  |  ---  |  ---------  |  --------------------------
p50 - 50 % sicher  |  120  |  29. April  |  Robuste Freilandpflanzen
p80 - 80 % sicher  |  132  |  11. Mai    |  Winterharte Kulturen
p90 - 90 % sicher  |  137  |  16. Mai    |  Frostempfindliche Pflanzen
p95 - 95 % sicher  |  140  |  18. Mai    |  Konservative Empfehlung


Methoden

Methode                                |  Zweck
-------------------------------------  |  ---------------------------------------------------
Quantilanalyse                         |  Direkte Perzentil-Empfehlung                        
Gumbel-Verteilung (EVT)                |  Rückgabeperioden & Extremwertmodellierung           
Logistische Regression                 |  Tägliche Frostwahrscheinlichkeit                    
Kernel Density Estimation + Bootstrap  |  Nicht-parametrische Wahrscheinlichkeitskurve mit CI 
Mann-Kendall-Test + Sen's Slope        |  Trendanalyse über ~30 Jahre                               
Backtesting + Brier Score              |  Modellvalidierung 


Daten

Quelle:    DWD Open Data — [opendata.dwd.de](https://opendata.dwd.de)
Station:   Neubulach-Oberhaugstett (ID 05562), 571 m ü. NN
Parameter: Tagesminimum Lufttemperatur 2 m (TNK)
Zeitraum:  April 1995 – Dezember 2024


Projektstruktur

projekt_frostfrei/
│
├── frost_analysis.ipynb   # Hauptnotebook
├── messwerte_neubulach.xlsx  # Rohdaten (DWD)
└── README.md


Installation

pip install pandas numpy matplotlib scipy scikit-learn pymannkendall plotly openpyxl


Ausführung

jupyter notebook frost_analysis.ipynb

Oder in JupyterLab:

jupyter lab

Anschließend im Notebook: Kernel → Restart & Run All Cells


Wichtigste Erkenntnisse

- Die Gumbel-Verteilung passt gut zu den Daten (KS-Test nicht verworfen)
  und erlaubt Rückgabeperioden über den Datensatz hinaus: ein Spätfrost
  nach dem 26. Mai tritt statistisch nur einmal in 20 Jahren auf
- Der Brier Score (0.13 Training / 0.16 Test) zeigt gute
  Generalisierung der logistischen Regression
- Der Mann-Kendall-Test ergibt keinen signifikanten Trend (p = 0.596)
  für 1995–2024 — die natürliche Variabilität überlagert bei ~30 Jahren
  ein mögliches Klimasignal
- Das Backtesting zeigt keine Verletzungen im Testzeitraum 2019–2024


Einschränkungen

- Zeitreihe von ~30 Jahren ist für Trendaussagen an der unteren Grenze
- Ergebnisse gelten für 571 m ü. NN — für andere Höhenlagen ist eine
  Korrektur von ~0.5–0.6 °C pro 100 m zu berücksichtigen
- Bodennaher Strahlungsfrost kann bei 2-m-Temperaturen knapp über 0 °C
  auftreten


Hinweis zur Entstehung

Dieses Projekt wurde in enger Zusammenarbeit mit Claude (Anthropic),
einem KI-Assistenten, erstellt. Im Sinne der Transparenz wird der
jeweilige Beitrag hier klar dokumentiert:

Eigene Leistung:

- Projektidee, Fragestellung und fachliche Ausrichtung
- Beschaffung und Vorverarbeitung der DWD-Rohdaten (Download,
  Power Query, Excel-Aufbereitung)
- Auswahl der DWD-Station auf Basis lokaler Gegebenheiten
- Ausführung, Debugging und schrittweise Korrektur aller Code-Zellen
  im eigenen JupyterLab
- Inhaltliche Entscheidungen (z. B. Stationswahl, Zeitfenster,
  Sicherheitsniveau p95 als Handlungsempfehlung)
- Kritische Überprüfung und Anpassung der Ergebnisse
  (z. B. Intercept-Korrektur in der Prognose-Zelle)

Beitrag von Claude (KI-Assistent):

- Vorschlag und Erläuterung der statistischen Methoden
  (Gumbel, Mann-Kendall, KDE, Bootstrap)
- Erstellung der Code-Vorlagen für alle Analyse- und
  Visualisierungsschritte
- Strukturierung des Notebooks und der Markdown-Zellen
- Fehlerdiagnose bei auftretenden Fehlermeldungen
- Erstellung des README

Fazit: Die inhaltliche Verantwortung, das Domänenwissen
(Facility Management, Nordschwarzwald, DWD-Daten) und die praktische
Durchführung lagen beim Autor. Claude diente als methodischer
Sparringspartner und hat die technische Umsetzung maßgeblich
unterstützt. Die Ergebnisse wurden eigenständig nachvollzogen
und kritisch bewertet.


Autor

Matthias Stenzig  
B.Eng. Wirtschaftsingenieurwesen Facility Management  
https://www.linkedin.com/in/matthias-stenzig-07334810b/ · https://github.com/mstenzig
