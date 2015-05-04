Die Gestaltung der Lernkarten beschränkt sich insbesondere im Fach Physik auf zwei Kernelemente:

1. Die Gestaltung der Lernkarte selber
1. Die Gestaltung der Formeln

###Grundsätzliches###

Oberste Priorität hat die *schnelle Erfassbarkeit* der Lernkarte: man sollte optimalerweise *auf einen Blick* den Inhalt erfassen können. Um dies zu gewährleisten sollte die Karte so einfach wie möglich strukturiert sein. Dies trifft im übrigen auch auf den Inhalt zu! So empfiehlt es sich eine serifenlose Schrift zu verwenden, da diese im allgemeinen schneller zu lesen sind. Ebenfalls aus diesem Grund sollte die Schriftart nicht zu klein gewählt werden, in der ersten Version dieser Lernhilfe wurden 24pt für den Untertitel (die Antwort) und 32pt für den Titel (die Frage) gewählt. Wichtige Textelemente können *kursiv* oder **fett** hervorgehoben oder unterstrichen werden.
Gleiches trifft natürlich auch für die Formeln zu, man kann kreativ alle Mittel benutzen um Formeln so einfach wie möglich zu strukturieren und so lesbar wie möglich zu gestalten.

## Erscheinungsbild der Inhalte ##

Wichtigste Eigenschaft sollte die einfache Erfassbarkeit der Inhalte sein. Dabei geht es nicht nur um eine möglichst *verständliche* Präsentation, sondern auch um eine möglichst gute Lesbarkeit. Unter anderem wird so ein hohes Lerntempo ermöglicht, vor allem jedoch wird so das möglichst intuitive Erfassen des Inhalts gefördert. Hierfür bieten sich vor allem serifenlose Schriftarten an. Neuere serifenlose Schriftarten werden speziell unter dem Gesichtspunkt der besseren Lesbarkeit weiterentwickelt, auch um eine möglichst einfache Zugänglichkeit zu gewährleisten (siehe dazu beispielsweise diese [Überlegungen](https://www.microsoft.com/typography/ctfonts/wordrecognition.aspx über die Erfassbarkeit von Schriftarten)).
Es empfiehlt sich im Sinne des Open-Source-Zugangs möglichst Schriftarten zu verwenden, welche ebenfalls einer Open Source Lizenz unterliegen. Ein guter Anlaufpunkt hierfür sind [von Google bereitgestellte Schriftarten] (http://www.google.com/fonts/#), beispielsweise [Inconsolata](http://www.google.com/fonts/specimen/Inconsolata). Da bei der Konzeption solche Überlegungen nachrangig waren, wurde in der ersten Fassung noch Segoe UI von Microsoft verwendet, unter anderem weil mit Segoe UI Symbol ein umfassender Unicode-Zeichensatz verfügbar ist.

###Verwendung von Symbolen###

Gelegentlich ist es sinnvoll, Formelelemente oder mathematische Symbole direkt im Textkörper einzubauen und keine Formeln zu verwenden, beispielsweise wenn der Textfluss nicht aufgebrochen werden soll um eine gute Lesbarkeit zu erhalten. In diesem Fall findet man die benötigten Symbole in der Unicode-Tabelle. Hierbei sind die wichtigsten Blöcke:
* [miscellaneous mathematical symbols A](http://unicode-table.com/en/blocks/miscellaneous-mathematical-symbols-a/)
* [letterlike symbols](http://unicode-table.com/en/blocks/letterlike-symbols/)
* [mathematical operators](http://unicode-table.com/en/blocks/mathematical-operators/)
* [arrows](http://unicode-table.com/en/blocks/arrows/)
[suplemental arrows A](http://unicode-table.com/en/blocks/suplemental-arrows-a/)

###Gestaltung der Formeln###

Auch für Formeln gilt: sie sollten so leicht lesbar wie möglich sein. Dies wird wieder durch eine passende Gestaltung erreicht und durch eine geeignete Schriftart unterstützt. Für die Formeln hat sich nach einigen Versuchen ebenfalls eine serifenlose Schriftart von Vorteil erwiesen. Im Fall von LibreOffice lässt sich die im Formeleditor verwendete Schriftart wie [hier beschrieben](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Seiten-erstellen-in-LibreOffice-Impress#anpassen-der-einstellungen-im-formeleditor) ändern.

Um ein übersichtliches Layout zu erhalten bieten sich mehrere Möglichkeiten an. Zuerst ist es sicher die Strukturierung der Formelelemente an sich, d.h. die sinnvolle Verwendung von Brüchen, Klammern und ähnlichem (Beispiel vielleicht?). Eine weitere Möglichkeit ist die Verwendung von farblicher Kodierung, um beispielsweise Zusammenhänge herauszustellen oder einzelne Komponenten auf einen Blick hervorzuheben.
Weiterhin kann man im Formeleditor die Abstände zwischen einzelnen Elementen anpassen, jedoch führt das nicht vollständig zu dem erwünschten Ergebnis, so dass man momentan noch manuell Anpassungen vornehmen muß.

Eine Liste der häufigsten Anpassungen ist:
* Zwischen einzelnen Variablen empfiehlt es sich einen kleinen Abstand ("\`") zu lassen
Dieser ersetzt sozusagen den Malpunkt: ~ cdot ~ ≙ \`
* Bei jeglichen Produkten ist es sinnvoll die einzelnen Faktoren mit einer kleinen Lücke ("`") zu trennen. Insbesondere macht dies vor oder nach Klammern, sowie Brüchen, Summen und Integralen Sinn. Nabla, Delta oder ähnliches hingegen sollten von dem verknüpften Ausdruck nicht getrennt werden.
* Brüche und Klammern, aber auch Summen- und Integralzeichen sollten durch einen kleinen Abstand vom Rest der Formeln abgegrenzt (man kann auch hier sich ein gedachtes Malzeichen ersetzt denken).
* Formelsymbole, wie `=, +, -`, Malzeichen und ähnliche Strukturierungen einer Formel sind grundsätzlich beiderseits von einer großen Lücke (`~`) einzufassen: ` ~+~ , ~-~ , ~times~ , ~cdot~ , ~=~ `. Das gleiche gilt natürlich auch wenn diese in Kombination vorkommen, wie beispielsweise `~= csup {"!"}~`.
* Große Abstände `~` ersetzen kleine Abstände: es gibt keine zwei Abstände nebeneinander, eine Ausnahme sind Trenner, beispielsweise wenn Text oder ein Pfeil einzelne Formeln trennt.
* Brüche sollten immer mit Bruchstrich ausgeschrieben werden. Dabei sollte der Bruch ein möglichst homogenes Element bilden
* Wurzeln grundsätzlich als Wurzel schreiben, nicht als Bruch im Exponenten - ausgeschrieben lässt sich die Struktur viel schneller erfassen.
* Zusammenhänge können mit Colorierungen verdeutlicht werden!
* Die große Lücke (`~`) wird auch in Brüchen verwendet, in hoch- bzw. tiefgestellten Ausdrücken wie Grenzen von Integralen, limes oder in Exponenten wird hingegen die kleine Lücke ("\`") verwendet.
* Es macht Sinn zur besseren Übersichtlichkeit im Formeleditor (also nicht für die dargestellte Formel) vor jedem (Un-)Gleichheitszeichen eine neue Zeile anzufangen, mit Ausnahme des ersten.
* Klammern können auch einseitig geschrieben werden, indem man eine davon durch `none` ersetzt: `left ( {...} right none`. Dies klappt insbesondere auch mit senkrechten Strichen: `left none {...} right rline`.
    * Eine weitere Möglichkeit senkrechte Striche in Formeln zu verwenden bietet der Befehl `divides`.