In diesem Schritt wird beschrieben wie man die Impress-Dateien in Grafiken exportiert.

![Übersicht über den Arbeitsablauf zur Kartenerstellung - Abschnitt Export](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/%C3%9Cbersicht_2.png)

> Wichtig: Impress lädt eingebettete Grafiken erst wenn sie dargestellt werden. Deswegen sollte man vor dem Exportieren alle Tafeln einmal anzeigen lassen, damit eingebette Grafiken geladen werden. Dazu genügt es auf der linken Seite die Vorschauleiste einmal komplett durchzublättern (geht auch schnell mit der per Maus bedienten Schiebeleiste, man muß nicht manuell durchblättern).

Hat man die zu exportierende Präsentation in LibreOffice Impress geöffnet, so findet man die Export-Funktion im Menü **File**, welches auch über die Tastenfolge `<Alt>,<f>` erreichbar ist:

![Aufrufen der Export-Option in LibreOffice](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_.png)

In dem sich öffnenden Fenster (Dateibrowser) wählt man das Zielverzeichnis aus. Es empfiehlt sich grundsätzlich ein speziell für den Export angelegtes Verzeichnis zu benutzen, im Beispiel `UniversalExport`. Wichtig ist, dass für jeden Satz Lernkarten ein zusätzliches eigenes (`dediziertes`) Unterverzeichnis angelegt werden muß, **der Name des Verzeichnisses wird später noch für die Erstellung der Importlisten verwendet und das Unterverzeichnis bei der autmatischen Weiterverarbeitung gelöscht**. Alternativ kann, falls mehrere Unterverzeichnisse erstellt werden sollen, im Verzeichnis `Hilfsmittel für Export` das Skript `automatisiert numerierte Ordner anlegen.bat" angepasst und aufgerufen werden (es muß nur der Grundname für die Ordner angepasst werden, da der Beispielordnername bereits in der vorliegenden Umsetzung verwendet wurde).

![Anlegen eines neuen Unterordners durch Rechtsklick in in den Exportordner](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_2.png)

Hier sieht man als Beispiel das angelegte und entsprechend benannte Unterverzeichnis des Zielverzeichnisses:

![Beispiel für ein dediziertes Unterverzeichnis für einen Satz Lernkarten im Exportordner](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_3.png)

In dieses Unterverzeichnis wird der Export ausgeführt. Dazu wird das Exportformat von `X PixMap (.xpm)` zu `HTML Document (Impress) (.html;.htm)` geändert:

![Ändern des Exportformats von X PixMap (.xpm) zu HTML Document (Impress) (.html;.htm)](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_4.png)

Man achtet darauf das Häkchen für `Automatic file name extension` gesetzt zu lassen und klickt auf `Save`:

!["Automatic file name extension" aktivieren](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_5.png)

Daraufhin öffnet sich ein neues Fenster, in welchem die Einstellungen für den HTML-Export festgelegt werden können. Dafür muss eine neue Vorlage erstellt werden:

![Erstellen einer neuen Exportvorlage](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_6.png)

Mit Klick auf `Next` kommt man zum nächsten Auswahlfenster.
Hier entfernt man das Häkchen vor `Create title page`, wodurch verhindert wird dass Vorschaubilder generiert werden, und belässt die Auswahl für das Exportformat auf `Standard HTML format`:

![Deaktivieren von "Create title page" und Auswahl von "Standard HTML format"](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_7.png)

### Grafikformat festlegen
Abschließend legt man das Exportformat für die Grafiken fest (`PNG`), wählt `High resolution (1024x768 pixels)` aus und wählt die Erstellung von Soundeffekten ab (`Export sounds when slide advances`). Zusätzlich sollte man `Export hidden slides` deaktivieren, damit keine bei der Erstellung versteckten Tafeln mitexportiert werden:

![Auswahl von "PNG" als Grafikformat und "High resolution" für die Auflösung](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_8.png)

Im nächsten Fenster bleibt `Text only` aktiviert:

![Auswahl von "Text only"](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_9.png)

Im letzten Fenster bleibt ebenfalls `Apply colour scheme from document` aktiviert und man wählt `Create` aus, um den Export durchzuführen:

![Auswahl von "Apply colour scheme from document" und Abschluß des Exportvorgangs](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_10.png)

Abschließend gibt man der so neu erstellten Exportvorlage einen Namen, um sie zukünftig verwenden zu können ohne alle Einstellungen erneut vornehmen zu müssen:

![Benennung der Vorlage für spätere Verwendung](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_11.png)

Bei erneutem Export genügt es so, nur noch die bereits erstellte Vorlage auszuwählen und mit `Create` den Export durchzuführen:

![Auswahl der bereits bestehenden Vorlage bei erneutem Export](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_2/Abb_2_12.png)

Fertig!
Im nächsten Schritt werden per Batch-Script aus den exportierten Datein die Importlisten für Anki erstellt und die Grafiken für die Weiterverarbeitung in GIMP vorbereitet.
