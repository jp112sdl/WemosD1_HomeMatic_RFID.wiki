Es müssen in der WebUI Systemvariablen angelegt werden. 
_(Einstellungen -> Systemvariable -> Neu)_

Typ **Logikwert** (wahr = ja, falsch = nein), Name:

- Alarm_ausgeloest _(wird "ja", wenn Alarm ausgelöst wurde)_
- Alarm_scharfschaltbar _(wird "ja", wenn die Bedingungen zum Scharfschalten erfüllt sind)_
- Alarmanlage_wird_scharf _(wird "ja", wenn die Scharfschaltung angefordert wurde)_
- Alarmanlage_scharf _(wird "ja", wenn nach 3. die Scharfschaltverzögerung abgelaufen ist)_

Typ **Werteliste**, Name:

- RFID_allowed _(enthält die zugelassenen RFID Chip IDs)_

Typ **Zeichenkette**, Name:

- RFID_command _(nimmt die Steuerbefehle vom Wemos D1 entgegen)_
- RFID_last _(zeigt die letzte verwendete RFID Chip ID an)_