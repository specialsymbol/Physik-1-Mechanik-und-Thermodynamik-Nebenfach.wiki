Die folgende Anleitung ist für Windows 7 geschrieben. LINUX-Nutzer haben möglicherweise bereits Git installiert und können den ersten Teil überspringen.

Zuerst lädt man sich [Git herunter](http://git-scm.com/downloads) und installiert es.
Anschließend legt man ein Verzeichnis an, hierfür empfiehlt sich entweder der Desktop (da man hoffentlich häufig darauf zugreift) oder das Benutzerverzeichnis. Wichtig ist, während der Installation die Explorer-Integration auszuwählen bzw. ausgewählt zu lassen. Alles andere belässt man in den Standardeinstellungen.

Als nächstes öffnet man die die Git-Bash mit Rechtsklick auf das angelegte Verzeichnis:

![Kontextmenü zum Öffnen der Git-Bash](http://i.imgur.com/uliCtcr.png)

In der Git-Bash führt man nun den folgenden Befehl aus:

    git init

Hiermit wird das Verzeichnis für Git initialisiert, unter anderem wird das (versteckte) Verzeichnis .git angelegt. *(Es ist nicht ganz klar, ob man diesen Schritt überhaupt braucht, da im übernächsten Schritt ein bereits existierendes Repository von Github geladen wird)*

###Das aktuelle gemeinsame Repository herunterladen###

Als nächstes führt man den Befehl

    git remote add origin https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach.git

aus.

Hiermit wird die Quelle für die auf Github gespeicherten Dateien festgelegt. Dieser Befehl muß normalerweise nur einmal ausgeführt werden.

Abschließend holt man sich die aktuellste auf Github gespeicherte Version des Projekts in das lokale Verzeichnis:

    git fetch --all
    git reset --hard origin/master

Später ist vor dem ausführen dieses Befehls darauf zu achten dass die letzten *lokalen* Änderungen in einem **commit** gespeichert und auf den Server geladen wurden. Für mehr Informationen siehe die interne Hilfe von Git (zu öffnen mit den Kommando `git help befehl`, also beispielsweise in dem Fall `git help reset` sowie `git help merge` und `git help rebase` für weiterführende Informationen).

###Eigene Änderungen / das eigene geänderte Repository anderen zur Verfügung stellen###

Hat man neue Dateien erstellt (beispielsweise eine neue Formel, oder eine neue Graphik), kann man überprüfen ob und wie das Repository geändert wurde

    git status

und die neuen Dateien hinzufügen:

    git add .

Dieser Befehl fügt nicht nur neue Dateien dem Index hinzu, er speichert auch geänderte Dateien ab, oder entfernt Dateien (wenn man den Schalter `-A` verwendet: `git add -A .`). Im Prinzip kann man diesen Befehl jederzeit ausführen wenn man etwas geändert hat. Durch diesen Befehl werden Dateien dem sogenannten **Staging**-Bereich hinzugefügt. Eine ausführlichere Erklärung dazu findet sich beispielsweise [hier](http://de.gitready.com/beginner/2009/01/18/the-staging-area.html).

Ist man mit einer Aufgabe fertig (beispielsweise dem kompletten Erstellen einer Lernkarte), so führt man den folgenden Befehl aus:

    git commit -m "Beschreibung der Aktion"

Der Schalter     -m     definiert hier einfach die folgenden Zeichen (in Anführungszeichen) als Nachricht, meist eine Beschreibung der ausgeführten Änderungen.

Dadurch wird ein neuer "Commit" (Beitrag) gespeichert.

Der Unterschied zu `git add` scheint der zu sein, dass `git commit` am besten dann ausgeführt wird wenn man einen größeren Arbeitschritt abgeschlossen hat, während `git add` auch Zwischenschritte erfasst. Man könnte auch `git commit -a` für Zwischenschritte verwenden, dadurch wird es allerdings unübersichtlich.

Hierdurch können Änderungen leicht verfolgt und, falls notwendig, auch rückgängig gemacht werden.

Abschließend müssen die Änderungen auch den anderen zugänglich gemacht werden:
Dies erreicht man durch Ausführen des Befehls

    git push

Hiermit werden sämtliche lokalen Beiträge (**Commits**!) wieder auf Github hochgeladen und damit allen anderen zur Verfügung gestellt.

### Ansehen eines alten Zustands

Möchte man den Stand des Projekts zu einem bestimmten "Zeitpunkt" (festgelegt durch die jeweiligen Commits) wiederherstellen, nutzt man den `checkout`-Befehl. So stellt beispielsweise folgender Befehl die ursprüngliche Fassung des Projekts direkt nach dem ersten Export aus Impress und vor der Weiterverarbeitung durch die erste Fassung des Skripts dar (commit #0a1f779):

    git checkout 0a1f779