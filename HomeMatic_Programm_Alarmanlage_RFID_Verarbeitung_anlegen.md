Name:
**Alarmanlage RFID-Verarbeitung**

Dieses Programm enthält das Skript zur Verarbeitung der Befehle vom Wemos D1

![rfid_command-verarbeitung](https://github.com/jp112sdl/WemosD1_HomeMatic_RFID/blob/master/Images/pgm_alarmanlage_rfid-verarbeitung.png)

Das Skript im SONST-Block sieht folgendermaßen aus:
```
string incoming = dom.GetObject("RFID_command").State();

if (incoming != "") {
  boolean isSet = false;
  string command = incoming.StrValueByIndex(";", 0);
  string rfid = incoming.StrValueByIndex(";", 1);
  dom.GetObject("RFID_last").State(rfid);
  var allowed_rfids = dom.GetObject("RFID_allowed").ValueList();
  string allowed_rfid;
  foreach(allowed_rfid, allowed_rfids.Split(";")) {
    if (rfid == allowed_rfid) { 
      dom.GetObject("Alarmanlage_wird_scharf").State(command);
      isSet = true;
    }
  }
dom.GetObject("RFID_command").State("");
}
```
