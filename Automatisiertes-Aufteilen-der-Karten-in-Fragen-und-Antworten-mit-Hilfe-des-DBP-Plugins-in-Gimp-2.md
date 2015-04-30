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

Hier wählt man alle Dateien aus und klickt anschließend auf "Add". Wichtig ist hierbei darauf zu achten, dass man sich wirklich im gewünschnten Ordner befindet. Gelegentlich ist man geneigt auf `Recently Used` zu klicken, dort wird jedoch nur eine begrenzte Menge aus dem Verlauf angezeigt.

D05

Die Dateien sind nun in DBP hinzugefügt.

D06

Unter dem Reiter `Crop` wird nun die Beschnittfunktion aktiviert (setzen des Häkchens vor `Enable`) und die Größe des Beschnitts festgelegt. Wie wir wissen ist der Fragebereich 1024 Pixel weit (x) und 170 Pixel hoch (y), der Beschnittbereich beginnt im Ursprung, also in der linken oberen Ecke: die x- respektive y-Position für den Anfang des Beschnittbereichs ist jeweils 0.

D07

Unter dem Reiter `Rename` wird als Zielverzeichnis der Ordner `collection.media` im Benutzerverzeichnis von Anki (`Benutzername\\Documents\\Anki\\Standard\\collection.media`) ausgewählt. Da die Frage exportiert wird, lässt man in Übereinstimmung mit der Ausgabe der [Batchdatei](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Generieren-der-Importlisten-f%C3%BCr-Anki-und-Vorbereiten-der-Grafiken-f%C3%BCr-die-Weiterbearbeitung-in-GIMP) in die Importlisten das Präfix Q voranstellen (`Add Prefix`):

D08

Abschließend legt man noch unter dem Reiter `Output` das Ausgabeformat fest. Wieder in Übereinstimmung mit der Ausgabe der [Batchdatei](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Generieren-der-Importlisten-f%C3%BCr-Anki-und-Vorbereiten-der-Grafiken-f%C3%BCr-die-Weiterbearbeitung-in-GIMP) in die Importlisten wird das Format `Portable Network Graphics` mit der Dateiendung `.png` gewählt:

D09

Die Einstellungen für den Export sind generell egal, aus Speicherplatzgründen empfiehlt sich eine nicht zu geringe Kompression (hier 7 von 9, 9 ist die höchste) und die Abwahl aller sonstigen Optionen.

D10

Durch Klick auf Start wird die Stapelverarbeitung gestartet.

D11

Für die Antworten setzt man nun unter dem Reiter `Crop` den Beschnittbereich auf 1024 Pixel weit (x) und 598 Pixel hoch (y), der Beginn des Beschnittsbereich liegt nun jedoch *unterhalb* des Bereichs für die Frage, also ist die y-Position auf 170 zu setzen.

D12

Unter dem Reiter `Rename` wird das Zielverzeichnis beibehalten, da nun die jedoch die Antwort exportiert wird, lässt man, erneut in Übereinstimmung mit der Ausgabe der [Batchdatei](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Generieren-der-Importlisten-f%C3%BCr-Anki-und-Vorbereiten-der-Grafiken-f%C3%BCr-die-Weiterbearbeitung-in-GIMP) in die Importlisten, das Präfix A voranstellen (`Add Prefix`):

D13

Nach Abschluß des Vorgangs kann nun das Plugin durch Klick auf `Quit` beendet sowie Gimp 2 geschlossen werden.