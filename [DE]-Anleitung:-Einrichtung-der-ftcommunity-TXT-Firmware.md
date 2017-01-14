### Voraussetzungen

* Eine MicroSD-Karte (microSD oder microSDHC, d.h. bis 32GB. Größere Karten werden vom TXT unter Umständen nicht erkannt). Die Größe ist nicht so wichtig (die Community-Firmware braucht weniger als 100MB), d.h. sogar eine Karte mit 1GB hat mehr als genug Platz.

* Eine Möglichkeit, ZIP-Dateien auf der MikroSD-Karte auszupacken.

### Installation

1. Zunächst musst Du die Standardfirmware des TXT auf Version 4.2.4 upgraden &mdash; das geht mit RoboPro. Die aktuelle Version von RoboPro findest Du hier: http://www.fischertechnik.de/ResourceImage.aspx?raid=10274

1. Anschließend musst Du den Bootloader freischalten, wie in der Anleitung von Fischertechnik erklärt: http://www.fischertechnik.de/ResourceImage.aspx?raid=10278

1. Danach lädst Du hier https://github.com/ftCommunity/ftcommunity-TXT/releases/latest das ZIP-Archiv mit der Community-Firmware herunter (der Link steht unten auf der Seite, aktuell ist die Datei "ftcommunity-txt-0.9.2.zip") und kopierst die drei enthaltenen Dateien auf eine FAT32 formtierte micoSD-Karte. 

1. Jetzt setzt du nur noch die microSD-Karte in den TXT ein und drückst den Startknopf. Nach kurzer Zeit sollte ein gelber Ladebalken und im unteren Bereich des Bildschirms die Aufschrift "Community Edition" erscheinen:

 ![Bootupscreen](https://raw.githubusercontent.com/ftCommunity/ftcommunity-TXT/master/board/fischertechnik/TXT/rootfs/etc/ftc-logo.png)

 Der erste Start kann eine Weile dauern, spätere Starts gehen dann etwas schneller.

### Community-Firmware benutzen

Nach dem Start siehst Du den Hauptbildschirm der Community-Firmware mit seinen runden App-Icons:

![Launcher](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/txt_cw.jpg "Beispielbild mit weiteren Apps")

Die schwarze Statusleiste am obren Rand zeigt die aktuelle Zeit und einige Symbole mit Systeminformationen. Antippen der Statusleiste klappt ein Info-Feld mit mehr Details aus:
 
![Launcher](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/launcher-with-info-menu.png "Hauptbildschirm mit ausgeklapptem Info-Bereich")

Tippen auf den unscharfen Bereich unter den Detail-Informationen bringt Dich zurück zum Hauptsbildschirm.

Wenn mehr als neun Apps auf dem TXT installiert sind, kannst Du durch antippen der dreieckigen Icons rechts unten bzw. links oben durch die installierten Apps blättern.

Und schließlich kannst Du durch antippen eines der runden App-Icons die zugehörige App starten &mdash; in diesem Beispiel die "About"-App, die ein paar Informationen über die Community-Firmware anzeigt:
 
![About](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/about.png "Screenshot der 'About'-App")

Einige Apps &mdash; darunter die "About"-App &mdash; stellen zusätzliche Optionen zur Verfügung, die über das "Drei-Balken-Symbol" links in der Titelzeile erreichbar sind:

![About](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/about-with-menu.png "Screenshot  der 'About'-App mit ausgeklapptem Options-Menü")

Mit dem "x" rechts in der Titelzeile oder mit einem kurzen Druck (eine Sekunde oder kürzer) auf den blau leuchtenden "ON/OFF"-Schalter des TXT beendest Du die App und kommst zum Hauptbildschirm zurück.

Ein längerer Druck (zwei Sekunden oder mehr) auf den "ON/OFF"-Schalter fährt den TXT herunter und schaltet ihn ab.

### Verbindung mit einem WLAN

Mit der "WiFi"-App kannst Du den TXT mit einem bestehenden WLAN-Netzwerk verbinden.

Die Netzwerkeinstellungen werden auf der SD-Karte gespeichert, und der TXT verbindet sich beim nächsten Start automatisch wieder mit dem Netzwerk wenn es in Reichweite ist.

Eine bestehende WLAN-Verbindung wird durch ein kleines WLAN-Signal in der Statusleiste des Hauptbildschirms angezeigt.

### Zugriff auf das Web-Interface

Die Community-Firmware stellt ein Web-Interface zur Verfügung, mit der man im Browser die auf dem TXT installierten Apps starten und verwalten kann. Um auf das Web-Interface zuzugreifen, gibst Du `http://<ip-addresse>` in die Addresszeile des Browsers ein. Dabei ist `<ip-addresse>` die IP-Adresse Deines TXT. Die IP-Addresse wird angezeigt, wenn Du die Statuszeile des Hauptbildschirms antippst.

Im Beispiel oben ist die IP-Addresse 192.168.0.30, d.h. Du würdest im Browser `http://192.168.0.30` eingeben um das Web-Interface zu starten. Achtung: dein TXT hat höchst wahrscheinlich eine andere IP-Addresse.

### RoboPro mit der Community-Firmware verwenden.

Mit der "FT-GUI"-App kannst Du aus der Community-Firmware die originale Benutzeroberfläche von Fischertechnik starten und RoboPro-Programme verwenden. Ein kurzer Druck auf den "ON/OFF"-Schalter (eine Sekunde oder kürzer) bringt dich zurück zum Hauptbildschirm der Community-Firmware.

Achtung: Auch wenn die originale Benutzeroberfläche läuft, bleiben die Netzwerkeinstellungen so wie in der Community-Firmware. Um RoboPro mit dem TXT zu verbinden, wählst du in RoboPro für die IP-Addresse "Andere/manuell" aus und gibst die IP-Addresse des TXT im Textfeld an.

Viel Spaß!