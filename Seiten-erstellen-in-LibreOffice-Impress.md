Nach dem Starten von LibreOffice Impress sieht man den folgenden Bildschirm:

01

Dies ist der Ausgangspunkt. Auf der rechten Seite sieht man die Layoutvorlagen. Als hilfreich hat sich die Verwendung der Vorlage "Title Slide" erwiesen, da diese bereits eine Aufteilung in zwei Bereiche beinhaltet.

Klickt man mit der rechten Maustaste auf die Layoutvorlage "Title Slide", kann man aus dem sich öffnenden Kontextmenü neue Tafeln einfügen oder das Layout wieder auf das der Vorlage (zurück-)setzen.

02

Bevor man mit der Erstellung von Inhalten startet, bietet es sich an die Formatvorlage anzupassen. Das Menü für Formatvorlagen lässt sich mit per Tastendruck auf die Funktionstaste `<F11>` aufrufen.

03a

Rechte Maustaste auf die zu verändernden Bereiche öffnet ein Kontextmenü, in welchem durch Auswahl der Option `Modify...` das entsprechende Element angepasst werden kann.

03

Die wichtigste Einstellung betrifft Schriftart und -größe. Es [empfiehlt sich](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Gestaltung-der-Lernkarten#grunds%C3%A4tzliches) eine serifenlose Schriftart in ausreichender Größe, für den Titel habe ich 32pt gewählt,

04

für den Untertitel 24pt.

05

Fertig! Jetzt kann begonnen werden die Lernkarten zu erstellen.

## Nützliche Hinweise

### Zu groß geratene Bereiche

Da die festgelegten Bereiche für Titel und Untertitel (respektive Frage und Antwort) aufgrund der Automatisierung unbedingt eingehalten werden müssen (siehe [hier](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Automatisiertes-Aufteilen-der-Karten-in-Fragen-und-Antworten-mit-Hilfe-des-DBP-Plugins-in-Gimp-2)) ist es gelegentlich notwendig den Inhalt an das Layout anzupassen, beispielsweise wenn in der Frage zu viel Text vorhanden ist:

06

Hierfür wird der Inhalt (also der Text) markiert, am besten per Tastenkombination `<Strg>+<a>`

07

und anschließend die Schriftart verkleinert. Dies kann man sowohl über das Properties Panel auf der rechten Seite wie auch über das Kontextmenü erreichen, am einfachsten ist jedoch die Schaltfläche für die Verkleinerung der Schriftart:

08

Dies wiederholt man so lange, bis sich der Rahmen für den Titel nicht mehr unter die Größe der Vorlage verringert. Dies stellt man in der Regel erst fest wenn ein weiterer Klick auf `Schriftgröße Verkleinern` keine weitere Verkleinerung des Rahmens nach sich zieht, um dann wieder den Text auf die Maximalgröße bei zur Vorlage unveränderter Rahmengröße zu erreichen muß man also einmal auf `Schriftgröße Vergrößern` klicken:

09

### Uneinheitlich formatierter Text

Gelegentlich wird bei der Bearbeitung die Formatierung des Textes mehrfach geändert, so dass am Ende der Inhalt sehr unübersichtlich gerät. Dies kann einfach durch Zurücksetzen auf die in der Formatvorlage festgelegten Einstellungen behoben werden. Hierfür markiert man wie gewohnt den Inhalt oder gleich den gesamten Rahmenbereich (per Klick auf den Rahmen oder indem man den Cursor in den Textbereich setzt und diesen anschließend per Escape-Taste `Esc` verlässt und eine Ebene zur Rahmenebene hinaufsteigt) und wählt aus dem sich per Rechtsklick öffnenden Kontextmenü die Option `Default` aus.

10

Meist wird hierdurch auch das Layout entfernt:

11

Um das in den Layoutvorlagen definierte Layout wieder herzustellen muß man erneut eine Ebene (zur gesamten Tafel) hinaufgehen und kann nun per Klick auf die Layoutvorlage im rechten Bildbereich das Layout wieder anwenden (Rechtsklick und Vorlage anwenden (`Apply to Selected Slides`) wie in 02 ist nicht nötig).

16

Möglicherweise sind die Layoutvorlagen nicht sichtbar, dann kann man sie einfach durch Klick auf das Schraubenschlüsselsymbol (`Properties`) wieder hervorholen. Ist die gesamte Sidebar nicht sichtbar kann man sie durch Setzen des Häkchens vor `Sidebar` im Menü `View` (erreichbar durch die Tastenfolge `<Alt> , <v>`) anzeigen lassen.

17

Zusätzliche Textfelder können bei Bedarf über die hervorgehobene Schaltfläche hinzugefügt werden, oder, wenn der einzufügende Text sich bereits im Zwischenspeicher befindet und man nicht in einem bereits existierenden Textfeld ist, per Tastenkombination `<Strg> + <v>`.

18

Möglicherweise muß man danach per Klick auf das Pfeilsymbol wieder zum Auswahlmodus zurückkehren, in welchem fast alle anderen Tätigkeiten ausgeführt werden:

19

Möchte man mehrere Karten auf einmal erstellen, so muß nicht umständlich jede Tafel per `Insert Slide` hinzugefügt werden, sondern man kann in der "Slide Pane" auf der linken Seite einige auswählen, per `<Strg> + <c>` kopieren und per `<Strg> + <v>` beliebig oft einfügen. Wählt man in der "Slide Pane" alle bereits vorhandenen Tafeln aus (beispielsweise durch `<Strg> + <a>`), kann man so effektiv die Anzahl einfach jeweils verdoppeln (ab einer bestimmten Anzahl von Tafeln benötigt man für flüssiges Arbeiten einen leistungsstarken Rechner - ca. 50-60 Tafeln für übliche Rechner an Hochschulen, ca 140 Tafeln für Spiele-PCs).

### Karten aus- und einblenden

Per Rechtsklick auf eine Tafel in der "Slide Pane" lässt sich diese ausblenden (`Hide Slide`)

21

oder wieder anzeigen (`Show Slide`):

22

## Anpassen der Einstellungen im Formeleditor

Die Schriftart lässt sich im Menüpunkt "Format" (erreichbar auch über `<Alt> , <o>`) unter dem Unterpunkt `Fonts...` einstellen:

A01

Um Schriftarten tatsächlich zu ändern klickt man auf `Modify`

A02

und wählt dort das zu ändernde Formelelement aus:

A03

Im sich öffnenden neuen Fenster kann man die Schriftart entsprechend auswählen.
Ich habe Corbel verwendet, kursiv  (italics) für Variablen, ansonsten Standard. Eine Besonderheit dieser Schriftart ist dass sie Mediävalziffern enthält. Das bricht Ziffernfolgen etwas auf und macht sie so einerseits schwerer lesbar, hebt sie andererseits aber auch hervor. Ob das hilfreich für eine Lernhilfe ist oder nicht müsste man eingehender untersuchen, der Nachteil der schlechteren Lesbarkeit wird meiner Meinung nach durch die Variation wieder wettgemacht.

Die Schriftgröße lässt sich ebenfalls im Menü "Format" einstellen, unter dem Punkt "Font Size...".

A04

Zu beachten ist, dass im Formeleditor eine Basisgröße festgelegt wird und einzelne Elemente proportional zu dieser Basisgröße skalieren:

A05

26pt gibt zusammen mit der Schriftart Corbel im Verhältnis zur im Fließtext auf den Lernkarten verwendeten Segoe UI bei 24pt ein stimmiges Bild.

Als letzten Punkt kann man noch die Abstände zwischen den Formelelementen anpassen:

A06

Dies ist insbesondere für die Abstände von und zu Bruchstrichen sowie unter Wurzeln sinnvoll. Für die Abstände *zwischen* einzelnen Variablen und anderen Formelelementen ist dies eher weniger sinnvoll, da so einige Gestaltungsmöglichkeiten verloren gehen (beispielsweise der fehlende Abstand zwischen Nabla oder Delta und der betreffenden Variable) und die Formeln bei zu großen Abständen eher unangenehm zu lesen werden. Für bessere Formatierungen siehe auch [dieser Abschnitt](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Gestaltung-der-Lernkarten#gestaltung-der-formeln).