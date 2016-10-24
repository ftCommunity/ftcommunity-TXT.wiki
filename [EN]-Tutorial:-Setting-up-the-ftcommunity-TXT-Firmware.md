### Prerequisites: 
* A microSD-Card (microSD or microSDHC, i.e. up to 32GB; please be aware that microSDXC will not work). Size really doesn't matter; the system needs less than 100MB, so even a card with 512 MB would suffice)
* A means to extract files from a ZIP-archive to the microSD-card

### Installation
1. Upgrade the Standard-Firmware to the latest Version 4.2.4 upgraden
You can find the update to RoboPro 4.2.4 (which will also update the TXT) here:
http://www.fischertechnik.de/en/ResourceImage.aspx?raid=10275

2. Enable booting from MicroSD-card (in Fischertechnik-terminology: "Activation Bootloader"). Please follow the official guide which is available here:
http://www.fischertechnik.de/ResourceImage.aspx?raid=10278

3. Download the latest version of the ftcommunity-TXT-firmware here (at the very bottom of the page):
https://github.com/ftCommunity/ftcommunity-TXT/releases/latest

  At the time of writing this was the file called "ftcommunity-txt-0.9.2.zip". Copy all three files contained therein to the microSD-card (which should be formatted with FAT32. If you don't know what that means and your card has 16GB or less: don't worry, you're set already)

4. Insert the microSD in the TXT and power it up. After a short time the yellow loading indicator should show up as well as the text "community edition" at the bottom half of the screen.

  ![Bootupscreen](https://raw.githubusercontent.com/ftCommunity/ftcommunity-TXT/master/board/fischertechnik/TXT/rootfs/etc/ftc-logo.png)

  The first startup will take a while (subsequently, the boot process will be a little faster). When the TXT is done booting, you should see the launcher with its circular icons:

  ![Launcher](https://raw.githubusercontent.com/wiki/ftCommunity/ftcommunity-TXT/txt_cw.jpg "Beispielbild mit weiteren Apps")

Enjoy!

Using the App "WiFi", you can connect to your local WiFi network. The IP-address of your TXT can be determined using the App "Netinfo" after selecting "wlan0" therein. You need this IP to connect to the TXT using RoboPro and to see the Web-Interface of the TXT.