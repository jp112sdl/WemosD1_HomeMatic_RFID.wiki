**Um RFID Chips / Karten für das System zuzulassen, geht man wie folgt vor:**

1. Die ID des Chips oder der Karte ermitteln

- In der HomeMatic WebUI die Seite "Status und Bedienung" -> "Systemvariable" aufrufen.

  - Den Status der Variable `RFID_last` beobachten.

  - Den gewünschten RFID Chip kurz vor den Leser halten (kurzer Piepton) und wieder entfernen (erneut kurzer Piepton).

    - Im Status der Variable ist nun die Chip ID zu sehen (z.B. `E187D360`)

  - Die Chip ID notieren, oder markieren und in die Zwischenablage kopieren

2. Die ID zu den zugelassenen IDs hinzufügen

- Nun nach "Einstellungen" -> "Systemvariable" wechseln.

  - Bei der Variable `RFID_allowed` auf den Button "Bearbeiten" klicken

  - Im Feld "Werte" die Chip ID gefolgt von einem ";" anfügen (`E187D360;`)
    - _(bei mehreren zugelassenen Chip IDs sieht die Werteliste bspw. so aus: `E187D360;09A5E33B;89C6DA43;`)_
 

  - Button "Ok" klicken. 

Fertig.