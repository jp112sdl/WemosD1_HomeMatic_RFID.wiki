## LED-Status
- kurzes Blinken ca. alle 4 Sekunden: Normalbetrieb/Bereitschaft

- dauerhaftes Leuchten: Alarmanlage (verzögert) scharfgeschaltet

## Buzzer
- 1x kurzer Piepton beim Gegenhalten eines Chips: RFID Chip wurde detektiert

- 1x kurzer Piepton bei Entfernen eines Chips: Alarmanlage wird unscharf geschaltet

- 1x langer Piepton: Alarmanlage wird scharfgeschaltet

- 10x kurzer Piepton: Alarmanlage nicht scharfschaltbar (Bedingung Alarm_scharfschaltbar nicht erfüllt)

- 3x kurzer Piepton: Chip ID nicht zugelassen

## Alarmanlage scharf/unscharf schalten
- **Scharf schalten:** Chip so lange gegen den Leser halten, bis einer langer Piepton ertönt

- **Unscharf schalten:** Chip kurz gegen den Leser halten (kurzer Piepton ertönt) und sofort wieder entfernen (erneut kurzer Piepton)