![Übersicht über den Arbeitsablauf für die Kartenerstellung - Abschnitt Aufteilen in Frage und Antwort](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/%C3%9Cbersicht_4.png)

Die exportierten Grafiken haben entsprechend der [Einstellung der Exportoptionen](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/1-Exportieren-der-Folien-aus-Impress-in-Grafiken#grafikformat-festlegen) eine Größe von 1024x768 Pixeln.

Die Grenze zwischen Titel und Untertitel verläuft bei 170 Pixeln von oben gezählt. Dies kann man einfach anhand einer exportierten Tafel überprüfen, in welcher der Titel- und Untertitelbereich unterschiedlich eingefärbt wurden:

![Position der Trennlinie ermitteln](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_.png)

Bewegt man den Mauszeiger in GIMP an eine bestimmte Stelle, wird unten links die Position des Mauszeigers angezeigt. In diesem Fall steht der Mauszeiger zwischen Titel und Untertitel bei `69x170`. Erstere Zahl bezeichnet die x-Position, letztere die y-Position, ausgehend von (0,0) oben links.

Das führt zu folgender Aufteilung für das automatische Zurechtschneiden der Grafiken:
Frage (Titel) 1024x170, Startposition (0,0)
Antwort (Untertitel) 1024x598, Startposition (0,170)

Für das automatische Zurechtschneiden benötigt Gimp das Plugin [David's Batch Porcessor](http://members.ozemail.com.au/~hodsond/dbp.html).

Nachdem dieser GIMP hinzugefügt wurde, findet man das Plugin im Menüpunkt "Filter", ebenfalls zu erreichen unter `<Alt> <r>` wenn das Hauptfenster aktiv ist:

![Starten des Batch-Prozessors unter "Filter"](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_2.png)

Nach Aufrufen des Plugins öffnet sich dessen Fenster:

![Hinzufügen von Dateien für die Stapelverarbeitung](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_3.png)

Zuerst werden die Quelldateien hinzugefügt. Diese befinden sich nach der Ausführung des Skripts in einem Unterordner `UE` in dem Ordner, in welchem das Skript ausgeführt wurde:

![Dateien müssen per "Add" explizit der Stapelverarbeitung hinzugefügt werden](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_.png)

Hier wählt man alle Dateien aus und klickt anschließend auf "Add". Wichtig ist hierbei darauf zu achten, dass man sich wirklich im gewünschnten Ordner befindet. Gelegentlich ist man versucht auf `Recently Used` zu klicken, dort wird jedoch nur eine begrenzte Menge an Dateien aus dem Verlauf angezeigt.

![Schließen der Dateiauswahl](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_5.png)

Nachdem die Dateien per "Add" hinzugefügt wurden kann man das Dateiauswahlfenster schließen.
Die Dateien sind nun in DBP hinzugefügt.

![Hinzugefügte Dateien in DBP](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_6.png)

Unter dem Reiter `Crop` wird nun die Beschnittfunktion aktiviert (setzen des Häkchens vor `Enable`) und die Größe des Beschnitts festgelegt. Wie wir wissen ist der Fragebereich 1024 Pixel weit (x) und 170 Pixel hoch (y), der Beschnittbereich beginnt im Ursprung, also in der linken oberen Ecke: die x- respektive y-Position für den Anfang des Beschnittbereichs ist jeweils 0.

![Auswahl des Beschnittbereichs](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_7.png)

Unter dem Reiter `Rename` wird als Zielverzeichnis der Ordner `collection.media` im Benutzerverzeichnis von Anki (`Benutzername\\Documents\\Anki\\Standard\\collection.media`) ausgewählt. Da die Frage exportiert wird, lässt man in Übereinstimmung mit der Ausgabe der [Batchdatei](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Generieren-der-Importlisten-f%C3%BCr-Anki-und-Vorbereiten-der-Grafiken-f%C3%BCr-die-Weiterbearbeitung-in-GIMP) in die Importlisten das Präfix Q voranstellen (`Add Prefix`):

![Ausgabeverzeichnis festlegen und Einstellen eines Präfix für den Frageteil (Q analog der Nomenklatur der Importdatei)](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_8.png)

Abschließend legt man noch unter dem Reiter `Output` das Ausgabeformat fest. Wieder in Übereinstimmung mit der Ausgabe der [Batchdatei](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Generieren-der-Importlisten-f%C3%BCr-Anki-und-Vorbereiten-der-Grafiken-f%C3%BCr-die-Weiterbearbeitung-in-GIMP) in die Importlisten wird das Format `Portable Network Graphics` mit der Dateiendung `.png` gewählt:

![Auswahl des Grafikformats PNG](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_9.png)

Die Einstellungen für den Export sind generell egal, aus Speicherplatzgründen empfiehlt sich eine nicht zu geringe Kompression (hier 7 von 9, 9 ist die höchste) und die Abwahl aller sonstigen Optionen.

![Start der Stapelverarbeitung](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_10.png)

Durch Klick auf Start wird die Stapelverarbeitung gestartet.

![Beendete Stapelverarbeitung](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_11.png)

Für die Antworten setzt man nun unter dem Reiter `Crop` den Beschnittbereich auf 1024 Pixel weit (x) und 598 Pixel hoch (y), der Beginn des Beschnittsbereich liegt nun jedoch *unterhalb* des Bereichs für die Frage, also ist die y-Position auf 170 zu setzen.

![Auswahl des Beschnittbereichs für die Antwort, man beachte die verschobene Startposition](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_12.png)

Unter dem Reiter `Rename` wird das Zielverzeichnis beibehalten, da nun die jedoch die Antwort exportiert wird, lässt man, erneut in Übereinstimmung mit der Ausgabe der [Batchdatei](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Generieren-der-Importlisten-f%C3%BCr-Anki-und-Vorbereiten-der-Grafiken-f%C3%BCr-die-Weiterbearbeitung-in-GIMP) in die Importlisten, das Präfix A voranstellen (`Add Prefix`):

![Ausgabeverzeichnis festlegen und Einstellen eines Präfix für den Antwortteil (A analog der Nomenklatur der Importdatei)](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_13.png)

Nach Abschluß des Vorgangs kann nun das Plugin durch Klick auf `Quit` beendet sowie Gimp 2 geschlossen werden.

![Beenden des Batch Processors](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_4/Abb_4_14.png)