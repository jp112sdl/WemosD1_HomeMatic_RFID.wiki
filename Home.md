# WemosD1 HomeMatic RFID Wiki

![rfid](https://github.com/jp112sdl/WemosD1_HomeMatic_RFID/blob/master/Images/rfid.jpg)

## Die Idee:

Realisierung einer Alarmanlage, die nicht wie bei herkömmlichen Anlagen bei Erkennung eines gültigen RFID Chips einen Schaltkontakt schließt, der sich leicht überbrücken lässt.

Es wir die ID des RFID Chips "live" gegen eine in der CCU hinterlegte Liste zugelassener RFID Chip IDs geprüft und daraufhin entsprechend scharf/unscharf geschaltet.

Die Kopplung an HomeMatic erfolgt dabei via WLAN.

## Voraussetzungen:
- Zuweisung einer festen IP für den Wemos D1 mini
- Installiertes [CUxD](https://github.com/jens-maus/cuxd/releases) Addon und ein erstelltes [Exec-Device](http://www.christian-luetgens.de/homematic/cuxd/installation/Installation.htm)

**Achtung: 
Beim Anlegen der Systemvariablen als auch bei der Verwendung der angelegten Systemvariablen in den Skripten ist es wichtig, dass auf Groß-/Kleinschreibung geachtet wird!**

Beispiel:
Eine Systemvariable `Testvariable` würde bei Verwendung in einem Skript `dom.GetObject("testvariable").Value();` zu einem Fehler führen, da `Testvariable` nicht das selbe wie `testvariable` ist.

# Viel Spaß beim Nachbauen!

**Hier noch ein paar Bilder:**

![front](https://github.com/jp112sdl/WemosD1_HomeMatic_RFID/blob/master/Images/front.jpg) 


![offen](https://github.com/jp112sdl/WemosD1_HomeMatic_RFID/blob/master/Images/offen.jpg) 


![innen](https://github.com/jp112sdl/WemosD1_HomeMatic_RFID/blob/master/Images/innen.jpg)

