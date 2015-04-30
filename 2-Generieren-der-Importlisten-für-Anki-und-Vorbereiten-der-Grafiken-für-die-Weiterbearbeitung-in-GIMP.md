Dieser Schritt wird vollständig von einem Batch-Script übernommen:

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

Dieses Script kann durch einen Doppelklick im Dateiexplorer aufgerufen werden. Hierfür speichert man den Inhalt in einer Datei beispielsweise namens `skript.txt` ab und benennt die Endung der Datei in `.bat` um.
Selbstverständlich kann die Datei auch aus der Kommandozeile direkt aufgerufen werden.

Einige Punkte, die bei der Anwendung zu beachten sind:

1. Die Datei sollte *ausschließlich* in einem Verzeichnis verwendet werden, welches dediziert für diesen Vorgang verwendet wird! **WARNUNG**: Alle bearbeiteten Verzeichnisse und darin vorhandene *überflüssige* Dateien werden bei Ausführung unwiderruflich gelöscht. Als *überflüssig* gelten alle Dateien, die für den Import in Anki nicht benötigt werden!
1. ALLE Unterverzeichnisse (mit Ausnahme eines eventuell vorhandenen Verzeichnis `UE`) werden bearbeitet
1. Eine wiederholte Anwendung ändert an bereits für den Import bzw. die Weiterverarbeitung in GIMP vorbereiteten Dateien nichts, da diese im Unterordner `UE` liegen. Importlisten werden nur geändert wenn der Ordnername identisch zu einem bereits verwendeten ist. Dabei werden die Listen nur erweitert und nicht überschrieben. Eine Aufstellung bereits verwendeter Ordnernamen findet man zusätzlich in der Datei `Verarbeitete Verzeichnisse.txt`
1. Die Namen der im Ausführungsverzeichnis vorhandenen Unterordner werden für die Benennung der darin vorhandenen Grafiken verwendet, daher ist auf eine sinnvolle Benennung zu achten