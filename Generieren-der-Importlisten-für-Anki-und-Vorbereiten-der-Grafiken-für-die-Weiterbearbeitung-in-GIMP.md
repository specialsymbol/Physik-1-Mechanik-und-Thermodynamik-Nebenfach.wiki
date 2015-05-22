![Übersicht über den Arbeitsablauf für die Kartenerstellung - Abschnitt Skript](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/%C3%9Cbersicht_3.png)

Dieser Schritt wird vollständig von einem Batch-Skript übernommen:

    @echo off
    cls
    setlocal
    
    for /f %%w in ('dir /b .\*.') do if not %%w==UE call :generatelist %%w
    goto :eof
    
    :generatelist
    if exist .\%~n1\thumb*.png del .\%~n1\thumb*.png
    for /f %%u in ('dir /b /o:d .\%~n1\*.png') do ren .\%~n1\%%~nu.png %~n1%%~nu.png
    for /f %%i in ('dir /b /o:d .\%~n1\*.png') do echo ^<img^ src^=^"Q%%i^"^>;^<img^ src^=^"A%%i^"^> >> .\%~n1import.txt
    if not exist .\UE md .\UE
    if exist .\UE move .\%~n1\*.png .\UE
    echo %~n1 >> .\"Verarbeitete Verzeichnisse.txt"
    rd /s /q %~n1
    goto :eof
    
    :eof
    endlocal

Dieses Script kann durch einen Doppelklick im Dateiexplorer aufgerufen werden. Hierfür legt man eine neue, leere Textdatei an

![Anlegen einer neuen Textdatei](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_3/Abb_3_.png)

und benennt diese aussagekräftig:

![Umbenennen der neuen Textdatei](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_3/Abb_3_2.png)

Anschließend öffnet man die neu erstellte Textdatei per Doppelklick oder, sofern sie bereits markiert ist, mit `<Enter>`

![Öffnen der neuen Textdatei](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_3/Abb_3_3.png)

und fügt das Skript, welches oben am Anfang dieses Abschnitts gezeigt wurde, per copy & paste ein:

![Einfügen des Skripts in die neue Textdatei](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_3/Abb_3_4.png)

Anschließend benennt man die Endung der Datei von `.txt` in `.bat` um, damit das Skript ausgeführt werden kann. Da in den meisten Systemen die Dateiendungen automatisch ausgeblendet werden um Fehlbedienungen zu vermeiden, empfiehlt es sich hierfür die Kommandozeile zu benutzen.
Diese ruft man bei Windows 7 über `Startmenü > All Programs > Accessories > Command Prompt` auf. Alternativ kann man die Tastenkombination `<Windows-Taste>+<r>` benutzen um Programme direkt zu starten und gibt im sich öffnenden Feld `cmd`, gefolgt von der `<Enter>`-Taste ein.

![Aufrufen der Kommandozeile und Umbenennen der Dateiendung sowie Aufruf des Skripts](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_3/Abb_3_5.png)

Selbstverständlich kann die Datei auch aus git kopiert und per Doppelklick aufgerufen werden.

Als Ergebnis erhält man einen Ordner, in welchem die zur Aufteilung vorbereiteten Dateien liegen, sowie mehrere Textdateien, in welchen die Importinformationen für Anki abgelegt sind.

![Resultat nach Ausführen des Skripts](https://github.com/specialsymbol/Physik-1-Mechanik-und-Thermodynamik-Nebenfach/blob/master/Grafiken%20verwendet%20f%C3%BCr%20Wiki/png/Abb_3/Abb_3_6.png)

Einige Punkte, die bei der Anwendung zu beachten sind:

1. Die Datei sollte *ausschließlich* in einem Verzeichnis verwendet werden, welches dediziert für diesen Vorgang verwendet wird! **WARNUNG**: Alle bearbeiteten Verzeichnisse und darin vorhandene *überflüssige* Dateien werden bei Ausführung unwiderruflich gelöscht. Als *überflüssig* gelten alle Dateien, die für den Import in Anki nicht benötigt werden!
1. **Alle** Unterverzeichnisse (mit Ausnahme eines eventuell vorhandenen Verzeichnis namens `UE`) im Exportverzeichnis werden bearbeitet
1. Eine wiederholte Anwendung ändert an bereits für den Import bzw. die Weiterverarbeitung in GIMP vorbereiteten Dateien nichts, da diese im Unterordner `UE` liegen. Importlisten werden nur geändert wenn der Ordnername identisch zu einem bereits verwendeten ist. Dabei werden die Listen nur erweitert und nicht überschrieben. Eine Aufstellung bereits verwendeter Ordnernamen findet man zusätzlich in der Datei `Verarbeitete Verzeichnisse.txt`
1. Die Namen der im Ausführungsverzeichnis vorhandenen Unterordner werden für die Benennung der darin vorhandenen Grafiken verwendet, daher ist auf eine sinnvolle Benennung zu achten