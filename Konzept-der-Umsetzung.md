In diesem Artikel werden die Vorüberlegungen zur Umsetzung des Konzepts erläutert.

Kerngedanke ist es eine Möglichkeit zu finden, eine möglichst flexible und vielfältige Möglichkeit zur Gestaltung der Lernkarten zu finden und diese dann ohne großen Aufwand in ein Lernprogramm zu integrieren. Insbesondere besteht die Notwendigkeit Formeln sowohl zu integrieren als auch ebenfalls flexibel und effizient zu gestalten, als auch Grafiken zur Visualisierung mancher Probleme einzubinden. Diese Möglichkeit bieten unter anderem Programme zur Erstellung von Präsentationen (Libreoffice Impress) zusammen mit einem Formeleditor (Libreoffice Math).

Auch im Sinne eines offenen Zugangs (siehe Open Access) können alle Programme durch funktional gleichwertige substituiert werden.

Da ein direkter Import aus Präsentationen in gängige Lernprogramme (siehe Entscheidungen zur Software) nicht möglich ist, wird folgender "Hack" angewandt:

Zuerst benötigt man ein Programm mit welchem Grafiken, bevorzugt im .png-Format ([Portable Network Graphics](https://de.wikipedia.org/wiki/Portable_Network_Graphics)), erstellt werden können. Es geht auch .jpg, Hauptsache, die Datei weist wenig Artefakte bei der Komprimierung auf und ist nicht allzu groß. Beispiele für solche Programme sind [Libreoffice](https://de.libreoffice.org/), [OpenOffice.org](https://www.openoffice.org/de/), oder eine [LaTeX](http://www.latex-project.org/)-Distribution, wie beispielsweise [MiKTeX ](http://miktex.org/) - oder auch [Microsoft Office](http://www.microsoftstore.com/store/msde/de_DE/cat/ThemeID.35463100/categoryID.64873300).

In diesem erstellt man die Lernkarten und fügt Inhalte hinzu - Grafiken, Diagramme, Formeln etc. Hinweise zur sinnvollen Gestaltung der Lernkarten findet man [hier](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Gestaltung-der-Lernkarten). Eine Lernkarte enthält immer Frage und Antwort gleichzeitig. Zum einen wird damit vermieden dass man in der Zuordnung durcheinander kommt, zum anderen lassen sich die Karten sowieso beinahe beliebig dicht beschreiben oder vergrößern. Jedoch ist gerade die Platzbeschränkung äußerst sinnvoll, siehe dazu mehr [hier](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Erstellen-der-Lernkarten-%28Layout%29).

Anschließend [exportiert](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Exportieren-der-Folien-aus-Impress-in-Grafiken) man die bereits erstellten Lernkarten aus dem Programm als Bilddatei, also als .png oder .jpg.

Diese sind die Grundlage für [Listen](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Generieren-der-Importlisten-f%C3%BCr-Anki-und-Vorbereiten-der-Grafiken-f%C3%BCr-die-Weiterbearbeitung-in-GIMP), welche später für den Import benutzt werden.

Im nächsten Schritt werden die Grafikdateien mit einem Bildbearbeitungsprogramm, welches Stapelverarbeitung unterstützt, [automatisiert zurechtgeschnitten](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Automatisiertes-Aufteilen-der-Karten-in-Fragen-und-Antworten-mit-Hilfe-des-DBP-Plugins-in-Gimp-2) - also aufgeteilt in Frage- und Antwortteil.

Schließlich müssen die so erstellten Frage- und Antwortkarten dem Lernprogramm [hinzugefügt](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Import-der-Fragen-und-Antworten-mit-Hilfe-der-Importlisten-in-Anki) werden.

Fertig!