Es müssen in der WebUI Systemvariablen angelegt werden. 
_(Einstellungen -> Systemvariable -> Neu)_

Typ **Logikwert** (wahr = ja, falsch = nein)

1. Alarm_ausgeloest _(wird "ja", wenn Alarm ausgelöst wurde)_
2. Alarm_scharfschaltbar _(wird "ja", wenn die Bedingungen zum Scharfschalten erfüllt sind)_
3. Alarmanlage_wird_scharf _(wird "ja", wenn die Scharfschaltung angefordert wurde)_
4. Alarmanlage_scharf _(wird "ja", wenn nach 3. die Scharfschaltverzögerung abgelaufen ist)_

Typ **Werteliste**

1. RFID_allowed _(enthält die zugelassenen RFID Chip IDs)_

Typ **Zeichenkette**

1. RFID_command _(nimmt die Steuerbefehle vom Wemos D1 entgegen)_
2. RFID_last _(zeigt die letzte verwendete RFID Chip ID an)_