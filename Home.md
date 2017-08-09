# WemosD1 HomeMatic RFID Wiki

**Beim Anlegen der Systemvariablen als auch bei der Verwendung der angelegten Systemvariablen in den Skripten ist es wichtig, dass auf Groß-/Kleinschreibung geachtet wird!**

Beispiel:
Eine Systemvariable `Testvariable` würde bei Verwendung in einem Skript `dom.GetObject("testvariable").Value();` zu einem Fehler führen, da `Testvariable` nicht das selbe wie `testvariable` ist.