![Übersicht über den Arbeitsablauf für die Kartenerstellung - Abschnitt Import in das Lernprogramm Anki](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/%C3%9Cbersicht_4.png)

Die Grafiken mit den Fragen und Antworten wurden bereits im Verlauf des letzten Schritts ([Aufteilung in Fragen und Antworten in Gimp 2](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Automatisiertes-Aufteilen-der-Karten-in-Fragen-und-Antworten-mit-Hilfe-des-DBP-Plugins-in-Gimp-2)) im richtigen Verzeichnis (`Benutzername\Documents\Anki\Standard\collection.media`) abgelegt. Wurde dies nicht getan, so muß man die zu importierenden Grafiken (sowohl Fragen als auch Antworten) dort hineinkopieren. Hier wird auch deutlich wieso die Dateien möglichst einzigartig benannt werden - Anki unterstützt keine Unterverzeichnisse im `collection.media`-Verzeichnis.

Hat man [Anki](http://ankisrs.net/) installiert und gestartet, startet man den Import über das Menü `Datei -> Import` oder die Tastenkombination `<Strg>+<i>`:

![Aufruf der Importfunkionalität in Anki](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_5/Abb_5_.png)

Man wählt im Arbeitsverzeichnis, in welchem das [Batch-Skript](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/wiki/Generieren-der-Importlisten-f%C3%BCr-Anki-und-Vorbereiten-der-Grafiken-f%C3%BCr-die-Weiterbearbeitung-in-GIMP) gestartet wurde, den zu importierende Satz Lernkarten aus:

![Auswahl der Importdatei für den betreffenden Satz Lernkarten](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_5/Abb_5_2.png)

Im nächsten Abschnitt werden die vorgegebenen Einstellungen beibehalten mit Ausnahme des Stapels, der nach Belieben umbenannt werden kann und sollte. Hierzu klick man auf das Feld mit dem aktuellen Stapelnamen (meist `default`). Wichtig ist, dass die Einstellung `HTML in Feldern zulassen` aktiviert bleibt.

![HTML Import in Feldern aktivieren und Zielstapel ändern](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_5/Abb_5_3.png)

Im Bildschirm `Stapel wählen` legt man mit Klick auf `Hinzufügen` einen neuen Stapel an

![Anlegen eines neuen Zielstapels](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_5/Abb_5_4.png)

und benennt diesen sinnvoll. Eine weitere Unterteilung eines Stapels wird durch Abgrenzen der Unter"kapitel" durch zwei Doppelpunkte `::` erreicht:

![Benennen des Zielstapels](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_5/Abb_5_5.png)

In diesem Fall wird in den Stapel `Physik für Nebenfach` in den Unterstapel `Kapitel 01` exportiert. Durch Klick auf `Importieren` wird der Importvorgang gestartet.

![Start des Importvorgangs](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_5/Abb_5_6.png)

So fährt man mit allen zu importierenden Sätzen an Frage/Antwortkombinationen fort:

![Auswahl der nächsten Importliste](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_5/Abb_5_7.png)

Wichtig ist, auch hier vor dem Import den Stapel umzubenennen, da sonst alle Karten im gleichen (Unter-)Stapel landen:

![Umbenennen des Zielstapels nicht vergessen](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_5/Abb_5_8.png)

Bei Klick auf `Hinzufügen` wird der ausgewählte Stapel bereits als Namensvorschlag übernommen und es muß nur noch die laufende Nummer oder ähnliches abgeändert werden:

![Hinzufügen übernimmt den Namen des markierten Stapels, so dass nur die laufende Nummer geändert werden muß](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_5/Abb_5_9.png)

Damit ein Vorschlag unterbreitet wird genügt es bereits wenn ein Stapel vorselektiert (grau hinterlegt) ist, meist der letzte verwendete - er muß nicht manuell markiert werden (wäre blau, vergleiche E09a).

![Ändern der laufenden Nummer](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_5/Abb_5_10.png)