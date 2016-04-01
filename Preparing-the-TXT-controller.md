## Update to latest official firmware for TXT-Controller 
The first step should be to update the official firmware to the latest version. The easiest way to achieve this is updating ROBOPro to its latest version and using the built-in firmware update method.

The latest Version of ROBOPro is available on the fischertechnik website under “Downloads” -> “Robotics (Software und mehr)” -> Section "ROBO Pro Software" (http://www.fischertechnik.de/home/downloads/Computing.aspx).

The latest version available on March 23, 2016 was Version 4.2.3. 

Direct download (ca. 214 MB) via http://www.fischertechnik.de/ResourceImage.aspx?raid=9232.

## Get TXT’s root password
Background: The root password for the embedded Linux on the TXT controller is set randomly at manufacture. To make the changes enabling booting the community firmware from microSD, root access to the TXT is required – thus we need the password. 

The password can be displayed by the TXT on its info-screen; but only after root-password display was enabled:

* Establish a network connection to the Connect to the TXT via SSH (see [[Prerequisites]] for IP-Addresses)
    * Login name: ROBOPro
    * Password: ROBOPro

* Execute the following command:  
    ``````````
    echo "showroot=1" > .TxtAccess.ini
    ``````````

* Reboot the TXT

Now you can read the root password in “Settings” -> “Info” (bottom Entry in the Info menu is now “Root password”.

Further details about enabling/ disabling root password display can be found on the fischertechnik website under “Downloads” -> “Robotics (Software und mehr)” -> Section "TXT" -> “[PDF] TXT Controller Root-Zugang“ (direct link: http://www.fischertechnik.de/ResourceImage.aspx?raid=8402)

## Modify Boot-Options on TXT
Before you can run the ftcommunity firmware, you will need to reconfigure the TXT to allow starting a firmware from the SD card. This needs to be done only once.

**Attention: This is the only step where the TXT could be “bricked”, so be sure to execute the commands exactly as shown.**

* Log on to the TXT via SSH (see above under “Get TXT’s root password”)
    * Username: root
    * Password: The TXT root password obtained above
* Then, execute the following four commands (all beginning with fw_setenv and including the " at the end):  
    _(Note: These commands are current as of April 1, 2016. At this time, the final configuration of the SD-card was still under discussion. Therefore, the commands may have to be changed later. However: Should you use the below commands although they are outdated, this will not harm your TXT. The only effect would be that the TXT won’t be able to boot the firmware on the SD-card. It will however boot the regular firmware if you just remove the SD-Card.)_

``````````
fw_setenv loadsduimg "fatload mmc 0 0x80200000 uImage"
``````````  

``````````
fw_setenv loadsddtb "fatload mmc 0 0x80F00000 am335x-kno_txt.dtb"
``````````  

``````````
fw_setenv setsdargs "setenv bootargs fbtft_device.name=txt_ili9341 fbtft_device.fps=10 console=ttyO0,115200 root=/dev/mmcblk0p2 rw rootwait quiet"
``````````  

``````````
fw_setenv bootboth "run reset_wl18xx; mtdparts default; nand read 0x80200000 NAND.uImage; nand read 0x80F00000 NAND.dtb; setenv bootargs fbtft_device.name=txt_ili9341 fbtft_device.fps=10 console=ttyO0,115200 ubi.mtd=10 root=ubi0:rootfs rootfstype=ubifs rootwait quiet; run loadsduimg loadsddtb setsdargs; fdt addr 0x80F00000; run opp; bootm 0x80200000 - 0x80F00000"
``````````  

Validate the settings by running  
``````````
fw_printenv loadsduimg loadsddtb setsdargs bootboth
``````````  

The result should be  
``````````loadsduimg=fatload mmc 0 0x80200000 uImage``````````  

``````````loadsddtb=fatload mmc 0 0x80F00000 am335x-kno_txt.dtb``````````  

``````````setsdargs=setenv bootargs fbtft_device.name=txt_ili9341 fbtft_device.fps=10 console=ttyO0,115200 root=/dev/mmcblk0p2 rw rootwait quiet``````````  

``````````bootboth=run reset_wl18xx; mtdparts default; nand read 0x80200000 NAND.uImage; nand read 0x80F00000 NAND.dtb; setenv bootargs fbtft_device.name=txt_ili9341 fbtft_device.fps=10 console=ttyO0,115200 ubi.mtd=10 root=ubi0:rootfs rootfstype=ubifs rootwait quiet; run loadsduimg loadsddtb setsdargs; fdt addr 0x80F00000; run opp; bootm 0x80200000 - 0x80F00000``````````  

If all settings are correct, activate them by running   
``````````
fw_setenv bootcmd "run bootboth"
``````````  

**Note: Compare the settings carefully and do not run this last command if any of the configuration settings are not OK. Changing 'bootcmd' with defective settings will brick your TXT and you will need to set up serial console access to the TXT to fix the boot loader configuration and make the TXT usable again.**