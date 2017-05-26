### Voraussetzungen

* Eine MicroSD-Karte (MicroSD oder MicroSDHC, d.h. bis **32GB**. Größere Karten werden vom TXT unter Umständen nicht erkannt!). Die Größe ist nicht so wichtig (die Community-Firmware braucht weniger als 100MB), d.h. sogar eine Karte mit 1GB hat mehr als genug Platz.
* Eine Möglichkeit, ZIP-Dateien auf der MicroSD-Karte auszupacken.

### Installation

1. Zunächst muss  die Standardfirmware des TXT auf Version 4.2.4 **upgegradet werden** &mdash; das geht mit RoboPro. Die aktuelle Version von RoboPro findest Du hier: http://www.fischertechnik.de/ResourceImage.aspx?raid=10274

1. Anschließend musst der **Bootloader freigeschaltet werden**, wie in der Anleitung von Fischertechnik es erklärt wird: http://www.fischertechnik.de/ResourceImage.aspx?raid=10278

1. Danach muss hier https://github.com/ftCommunity/ftcommunity-TXT/releases/latest das ZIP-Archiv mit der Community-Firmware **heruntergeladen werden** (der Link steht unten auf der Seite, aktuell ist die Datei "ftcommunity-txt-0.9.2.zip")
 
1. Dann muss das **ZIP-Archiv entpackt** werden und die **3 enthaltenen Datein** auf die microSD-Karte (formatiert im FAT32 Format) **kopiert werden**

1. Jetzt setzt muss nur noch die microSD-Karte in den **TXT eigesetzt werden** und der **Startknopf betätigt werden**
1. Nach kurzer Zeit sollte ein gelber Ladebalken und im unteren Bereich des Bildschirms die **Aufschrift "Community Edition" erscheinen**:

 ![Bootupscreen](https://raw.githubusercontent.com/ftCommunity/ftcommunity-TXT/master/board/fischertechnik/TXT/rootfs/etc/ftc-logo.png)

 (Der erste Start kann eine Weile dauern, spätere Starts gehen dann etwas schneller.)

### Community-Firmware benutzen

Nach dem Start ist der Hauptbildschirm der Community-Firmware mit seinen runden App-Icons zu sehen:

![Launcher](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/txt_cw.jpg "Beispielbild mit weiteren Apps")

Die schwarze Statusleiste am oberen Rand zeigt die aktuelle Zeit und einige Symbole mit Systemstatusinformationen. Antippen der Statusleiste klappt ein Info-Feld mit mehr Details aus:
 
![Launcher](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/launcher-with-info-menu.png "Hauptbildschirm mit ausgeklapptem Info-Bereich")

Tippen auf den unscharfen Bereich unter den Detail-Informationen bringt einen zurück zum Hauptbildschirm.


Und schließlich kannst durch antippen eines der runden App-Icons die zugehörige App gestartet werden
 (_I****n diesem Beispiel die "About"-App, die ein paar Informationen über die Community-Firmware anzeigt_):
 
![About](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/about.png "Screenshot der 'About'-App")

Einige Apps (_darunter die "About"-App_) stellen zusätzliche Optionen zur Verfügung, die über das "**Drei-Balken-Symbol**" links in der Titelzeile erreichbar sind:

![About](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/about-with-menu.png "Screenshot  der 'About'-App mit ausgeklapptem Options-Menü")

Mit dem "**X**" rechts in der Titelzeile oder mit einem kurzen Druck (eine Sekunde oder kürzer) auf den blau leuchtenden "ON/OFF"-Schalter des TXT wird die App beendet und kommt zum Hauptbildschirm zurück.

Ein längerer Druck (_zwei Sekunden oder mehr_) auf den "**ON/OFF**"-Schalter fährt den TXT herunter und schaltet ihn aus.

### Verbindung mit einem WLAN

Mit der "**WiFi-App**" kannst der TXT mit einem bestehenden WLAN-Netzwerk verbunden werden.

Die Netzwerkeinstellungen werden auf der microSD-Karte gespeichert, und der TXT verbindet sich beim nächsten Start automatisch wieder mit dem Netzwerk, wenn es in Reichweite ist.

Eine bestehende WLAN-Verbindung wird durch ein kleines WLAN-Signal in der Statusleiste des Hauptbildschirms angezeigt.

### Zugriff auf das Web-Interface

Die Community-Firmware stellt ein Web-Interface zur Verfügung, mit der im Browser die auf dem TXT installierten Apps gestartet und verwaltet werden können. Um auf das Web-Interface zuzugreifen, wird "**http://IP-Adresse**" in die Addresszeile des Browsers eingegeben. Dabei ist "**IP-Adresse**" die IP-Adresse des TXT. Die IP-Adresse wird angezeigt, wenn die Statuszeile des Hauptbildschirms angetippt wird.

Im Beispiel oben ist die IP-Addresse 192.168.0.30, d.h. im Browser würde "http://192.168.0.30" eingeben um das Web-Interface zu starten. 

**Achtung: der TXT hat normalerweise eine andere IP-Addresse.**

### RoboPro mit der Community-Firmware verwenden.

Mit der "**FT-GUI**"-App kann die Community-Firmware die originale Benutzeroberfläche von Fischertechnik starten und RoboPro-Programme verwenden. Ein kurzer Druck auf den "**ON/OFF**"-Schalter (eine Sekunde oder kürzer) bringt einen zurück zum Hauptbildschirm der Community-Firmware.

**Achtung: Auch wenn die originale Benutzeroberfläche läuft, bleiben die Netzwerkeinstellungen so wie in der Community-Firmware!
 Um RoboPro mit dem TXT zu verbinden, wird in RoboPro für die IP-Addresse "Andere/manuell" ausgewählt und gibt die IP-Adresse des TXT im Textfeld an.**

# **Viel Spaß!**