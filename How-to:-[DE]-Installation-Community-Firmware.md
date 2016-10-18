Zunächst musst du die Standardfirmware auf RoBoPro 4.2.4 upgraden. Anschließend musst du den Bootloader Freischalten, wie in der Anleitung von Fischertechnik erklärt: http://www.fischertechnik.de/ResourceImage.aspx?raid=10278

Anschließend lädst du hier https://github.com/ftCommunity/ftcommunity-TXT/releases/latest die Datei "ftcommunity-txt-0.9.2.zip" (ganz weit unten) herunter und kopierst die drei Dateien auf eine FAT32 formtierte micoSD-Karte. Jetzt muss blos noch die micoSD-Karte in den TXT und der Startknopf am TXT betätigt werden. Dann sollte nach kurzer Zeit im unteren bereich des Bildschirms die Aufschrift "Community Edition" erscheinen.

![Bootupscreen](https://raw.githubusercontent.com/ftCommunity/ftcommunity-TXT/master/board/fischertechnik/TXT/rootfs/etc/ftc-logo.png)

Nach etwas Warten sollten dich jetzt einige runde Symbole begrüßen.

![Launcher](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/txt_cw.jpg "Beispielbild mit weiteren Apps")

Jetzt kannst du dich jetzt nach Herzenslust austoben.
In der App "WiFi" kannst du dich mit deinem W-LAN-Netzwerk verbinden und anschließend in der App "Netinfo" "wlan0" auswählen und die IP-Adresse in RoBoPro nach der Auswahl des Controllertyps einge en. Auch kannst du nach der Eingabe der IP-Adresse im Webbrowser das Webinterface abrufen.