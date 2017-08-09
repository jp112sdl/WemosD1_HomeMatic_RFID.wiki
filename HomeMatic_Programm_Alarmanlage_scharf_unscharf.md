Name:
**Alarmanlage scharf/unscharf**

![scharf-unscharf](https://github.com/jp112sdl/WemosD1_HomeMatic_RFID/blob/master/Images/pgm_alarmanlage_scharf_unscharf.png)

Das Skript im DANN-Block:

`dom.GetObject("CUxD.CUX2801001:1.CMD_EXEC").State("echo 1 | /usr/bin/socat - udp-sendto:<ip-des-wemos>:6673");`

Das Skript im SONST-Block:

`dom.GetObject("CUxD.CUX2801001:1.CMD_EXEC").State("echo 0 | /usr/bin/socat - udp-sendto:<ip-des-wemos>:6673");`

_\<ip-des-wemos\> ist dabei durch die tatsächliche IP-Adresse zu ersetzen_