Die exportierten Grafiken haben entsprechend der [Einstellung der Exportoptionen](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/1-Exportieren-der-Folien-aus-Impress-in-Grafiken#grafikformat-festlegen) eine Größe von 1024x768 Pixeln.

Die Grenze zwischen Titel und Untertitel verläuft bei 170 Pixeln von oben gezählt. Dies kann man einfach anhand einer exportierten Tafel überprüfen, in welcher der Titel- und Untertitelbereich unterschiedlich eingefärbt wurden:

D01

Bewegt man den Mauszeiger in GIMP an eine bestimmte Stelle, wird unten links die Position des Mauszeigers angezeigt. In diesem Fall steht der Mauszeiger zwischen Titel und Untertitel bei `69x170`. Erstere Zahl bezeichnet die x-Position, letztere die y-Position, ausgehend von (0,0) oben links.

Das führt zu folgender Aufteilung für das automatische Zurechtschneiden der Grafiken:
Frage (Titel) 1024x170, Startposition (0,0)
Antwort (Untertitel) 1024x598, Startposition (0,170)

Für das automatische Zurechtschneiden benötigt Gimp das Plugin [David's Batch Porcessor](http://members.ozemail.com.au/~hodsond/dbp.html).

Nachdem dieser GIMP hinzugefügt wurde, findet man das Plugin im Menüpunkt "Filter", ebenfalls zu erreichen unter `<Alt> <r>` wenn das Hauptfenster aktiv ist:

D02

Nach Aufrufen des Plugins öffnet sich dessen Fenster:

D03

Zuerst werden die Quelldateien hinzugefügt. Diese befinden sich nach der Ausführung des Skripts in einem Unterordner `UE` in dem Ordner, in welchem das Skript ausgeführt wurde:

D04

Hier wählt man alle Dateien auf und klickt anschließend auf "Add".

