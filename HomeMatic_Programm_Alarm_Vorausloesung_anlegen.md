Name:
**Alarm Vorauslösung**

Dieses Programm wird ausgeführt, wenn ein Auslöser (zB Fensterkontakt wird geöffnet) dazu führt, dass der Alarm ausgelöst werden soll. Es bleibt bis zum tatsächlichen Auslösen des Alarms noch eine einstellbare Verzögerung. Eine Information wird bereits an den Wemos gesandt, um durch Piepen die Vorauslösung anzukündigen

![alarm-vorausloesung](https://github.com/jp112sdl/WemosD1_HomeMatic_RFID/blob/master/Images/pgm_alarmvorausloesung.png)

Skript im DANN-Block:

```
dom.GetObject("CUxD.CUX2801001:1.CMD_EXEC").State("echo 2 | /usr/local/addons/cuxd/extra/socat - UDP-DATAGRAM:<ip-des-wemos>:6673");`
```

_\<ip-des-wemos\> ist dabei durch die tatsächliche IP-Adresse zu ersetzen_