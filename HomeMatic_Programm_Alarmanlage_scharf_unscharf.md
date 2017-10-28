Name:
**Alarmanlage scharf/unscharf**

![scharf-unscharf](https://github.com/jp112sdl/WemosD1_HomeMatic_RFID/blob/master/Images/pgm_alarmanlage_scharf_unscharf.png)

Das Skript im DANN-Block:

`dom.GetObject("CUxD.CUX2801001:1.CMD_EXEC").State("echo 1 | /usr/local/addons/cuxd/extra/socat - UDP-DATAGRAM:<ip-des-wemos>:6673");`

Das Skript im SONST-Block:

`dom.GetObject("CUxD.CUX2801001:1.CMD_EXEC").State("echo 0 | /usr/local/addons/cuxd/extra/socat - UDP-DATAGRAM:<ip-des-wemos>:6673");`

_\<ip-des-wemos\> ist dabei durch die tatsächliche IP-Adresse zu ersetzen_

**Einsatz mehrerer Wemos-RFID-Geräte**<br>
statt `UDP-DATAGRAM:<ip-des-wemos>:6673` <br>
ist `UDP-DATAGRAM:<Subnetz>.255:6673,broadcast`<br>in den Skriptbefehlen zu verwenden!<br>
_Beispiel: Ist das eigene Subnetz 192.168.178.xxx, dann lautet der Parameter `UDP-DATAGRAM:192.168.178.255:6673,broadcast`_