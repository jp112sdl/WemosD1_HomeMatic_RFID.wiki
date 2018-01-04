Um eine Kommunikation mit HomeMatic zu ermöglichen, müssen dem Wemos D1 mini noch Konfigurationsdaten mitgeteilt werden.

Starten des Konfigurationsmodus:
1. Herstellen der Stromversorgung des Wemos D1 mini
2. die rote LED blinkt nun 4 Sekunden lang
    - innerhalb dieser Zeit den Taster gedrückt halten, bis die rote LED dauerhaft leuchtet
3. der Konfigurationsmodus ist nun aktiv

Es kann nun am PC/Laptop nach neuen WLANs in der Umgebung gesucht werden. Nach wenigen Sekunden taucht dabei ein neues WLAN mit dem namen HM-RFID-xx:xx:xx:xx:xx:xx auf. _(xx:xx:xx:xx:xx:xx = MAC-Adresse des Wemos D1 mini)_

Nachdem man sich mit diesem WLAN verbunden hat, öffnet sich (je nach Betriebsystem) die Konfigurationswebseite automatisch.
Passiert dies nicht nach ca. 20 Sekunden, ist die Seite <http://192.168.4.1> in einem Browser aufzurufen.

Auf der jetzt ersichtlichen Webseite sind die Informationen wie abgebildet einzutragen _(Bei Verwendung des RFID-Leser RDM6300 den Haken setzen bei "RDM6300 verwenden", ansonsten wird standardmäßig der MFRC522 verwendet)_:
![wemos-cfg](https://github.com/jp112sdl/WemosD1_HomeMatic_RFID/blob/master/Images/wemos_wifimanager_cfg.png)

**Achtung: Die Namen der Variablen müssen der Schreibweise entsprechen, wie sie als HomeMatic Systemvariable erstellt wurden (auf Groß-/Kleinschreibung achten!).**

_(Es kann an dieser Stelle eine feste IP vergeben werden. Alternativ lässt sich auch im Router ein statisches DHCP einrichten, so dass der Wemos D1 mini immer dieselbe IP zugewiesen bekommt)_