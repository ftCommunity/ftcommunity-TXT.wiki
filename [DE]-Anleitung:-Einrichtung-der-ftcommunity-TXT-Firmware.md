Zunächst musst du die Standardfirmware des TXT auf RoBoPro 4.2.4 upgraden. Anschließend musst du den Bootloader freischalten, wie in der Anleitung von Fischertechnik erklärt: http://www.fischertechnik.de/ResourceImage.aspx?raid=10278

Anschließend lädst du hier https://github.com/ftCommunity/ftcommunity-TXT/releases/latest die Datei "ftcommunity-txt-0.9.2.zip" (ganz weit unten) herunter und kopierst die drei Dateien auf eine FAT32 formtierte micoSD-Karte. Jetzt setzt du nur noch die microSD-Karte in den TXT ein und drückst den Startknopf. Dann sollte nach kurzer Zeit ein Ladebalken und im unteren Bereich des Bildschirms die Aufschrift "Community Edition" erscheinen.

![Bootupscreen](https://raw.githubusercontent.com/ftCommunity/ftcommunity-TXT/master/board/fischertechnik/TXT/rootfs/etc/ftc-logo.png)

Nach etwas Warten sollten dich jetzt einige runde Symbole begrüßen.

![Launcher](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/txt_cw.jpg "Beispielbild mit weiteren Apps")

Jetzt kannst du dich nach Herzenslust austoben.
In der App "WiFi" kannst du dich mit deinem W-LAN-Netzwerk verbinden. Die IP-Adresse deines TXT findest du in der App "Netinfo" im Unterpunkt "wlan0". Diese benötigst du unter anderem für die Verbindung des TXT zu RoboPro oder um die Weboberfläche des TXT's zu sehen.