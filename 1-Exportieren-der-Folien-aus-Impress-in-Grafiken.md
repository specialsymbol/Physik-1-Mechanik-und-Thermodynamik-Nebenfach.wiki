In diesem Schritt wird beschrieben wie man die Impress-Dateien in Grafiken exportiert.

> Wichtig: Impress lädt eingebettete Grafiken erst wenn sie dargestellt werden. Deswegen sollte man vor dem Exportieren alle Tafeln einmal anzeigen lassen, damit eingebette Grafiken geladen werden. Dazu genügt es auf der linken Seite die Vorschauleiste einmal komplett durchzublättern (geht auch schnell mit der per Maus bedienten Schiebeleiste, man muß nicht manuell durchblättern).

Hat man die zu exportierende Präsentation in LibreOffice Impress geöffnet, so findet man die Export-Funktion im Menü **File**, welches auch über die Tastenfolge `<Alt>,<f>` erreichbar ist:

B01

In dem sich öffnenden Fenster (Dateibrowser) wählt man das Zielverzeichnis aus. Wichtig ist, dass ein eigenes Verzeichnis angelegt werden muß, **der Name des Verzeichnisses wird später noch für die Erstellung der Importlisten verwendet**.

B02

Hier sieht man als Beispiel das angelegte und entsprechend benannte Unterverzeichnis des Zielverzeichnisses:

B03

In dieses Unterverzeichnis wird der Export durchgeführt, dazu wird das Exportformat von `X PixMap (.xpm)` zu `HTML Document (Impress) (.html;.htm)` geändert:

B04

Man lässt das Häkchen für `Automatic file name extension` gesetzt und klickt auf `Save`:

B05

Daraufhin öffnet sich ein neues Fenster, in welchem die Einstellungen für den HTML-Export festgelegt werden können. Dafür muss eine neue Vorlage erstellt werden:

B06

Mit Klick auf `Next` kommt man zum nächsten Auswahlfenster.
Hier entfernt man das Häkchen vor `Create title page`, wodurch verhindert wird dass Vorschaubilder generiert werden, und belässt die Auswahl für das Exportformat auf `Standard HTML format`:

B07

### Grafikformat festlegen
Abschließend legt man das Exportformat für die Grafiken fest (`PNG`), wählt `High resolution (1024x768 pixels)` aus und stellt sicher, dass sowohl keine Soundeffekte generiert werden (`Export sounds when slide advances`) und `Export hidden slides` deaktiviert ist (damit versteckte Tafeln nicht mitexportiert werden):

B08

Im nächsten Fenster bleibt `Text only` aktiviert:

B09

Im letzten Fenster bleibt ebenfalls `Apply colour scheme from document` aktiviert und man wählt `Create` aus, um den Export durchzuführen:

B10

Abschließend gibt man der so neu erstellten Exportvorlage einen Namen, um sie zukünftig verwenden zu können ohne alle Einstellungen erneut vornehmen zu müssen:

B11

Bei erneutem Export genügt es so, nur noch die bereits erstellte Vorlage auszuwählen und mit `Create` den Export durchzuführen:

B15

Fertig!
Im nächsten Schritt werden per Batch-Script aus den exportierten Datein die Importlisten für Anki erstellt und die Grafiken für die Weiterverarbeitung in GIMP vorbereitet.
