The following assumes that the TXT is running the ftcommunity-TXT firmware!

# Connecting to the TXT
## Establishing a connection
* Linking the TXT to an existing WiFi Network
    * In the launcher, tap on the WiFi-App and enter your credentials
    * In the launcher, tap on the NetInfo-App and select wlan0 in the drop-down menu on top to find out the IP-Address of your TXT
* Connecting via USB on Windows  
    If all works well, the TXT is shown in the Windows Device Manager (type devmgmt in the start menu to run the Device Manager) under "Network adapters" as "Generic RNDIS device" after it is plugged in. The TXT should then be reachable via its default IP (192.168.7.2).

    On some Versions of Windows the TXT might be recognized as Serial Port (COM) (confirmed for Windows 10 x64 Pro), on others as RNDIS device, but with no driver installed automatically (confirmed for Windows 7).
    In this case:  
    * Download the following driver from Microsoft: "Acer Incorporated. - Other hardware - USB Ethernet/RNDIS Gadget" (http://www.catalog.update.microsoft.com/ScopedViewRedirect.aspx?updateid=37e35bd4-d788-4b83-9416-f78e439f90a2) and extract the CAB-File to a location of your choice (Note as of October 2016: MS seems to be restructuring its Update Catalog; the link may not work. Try searching the web for "USB Ethernet/RNDIS Gadget Driver" or 37e35bd4-d788-4b83-9416-f78e439f90a2. The "driver" itself just consists of two files, "rndis.cat" [~7KB] and "RNDIS.inf" [~4KB].

      Despite being labelled as "Acer driver" it worked well on my Lenovo system. 
    * In the Device Manager, right click on the COM-Port created by the TXT (the one that appears and disappears when you attach and detach the TXT) or the RNDIS-Device that is missing the driver and select "Update Driver Software". Select "Search for driver on this computer" and in the following dialog pick the location where you extracted the driver files in the previous step. 
    * After installation, the COM-Port should immediately disappear, instead the "Generic RNDIS device" should show up under "Network adapers".   
    The TXT should now be reachable via its default IP (192.168.7.2) without any reboot or further configuration.

* Connecting via Bluetooth  
tbd

## Using the connection 
There are several options to interact with the TXT.:

* SSH (eg. using PuTTY) and sFTP (eg. using FileZilla)
    * Host: [Your TXT IP - see above]
    * Username: ftc
    * Password: [none]
* Web-Browser
    In addition to showing the apps (which are also listed on the TXT's main screen) the web interface allows you to upload your own apps to the TXT
    * Address: http://[Your TXT IP - see above]  
    The web-infterface currently looks somewhat like this:  
    ![](www_main.jpeg)

# Usage notes
## Finding the apps in the file system
The apps shown in the launcher are located here:  
`/opt/ftc/apps`  

## The blue button
* Short press: Close the current app and return to app launcher
* Long press: Shut down the TXT

# Tweaks & Know-how
## using the console to setup WiFi
If you want to avoid typing the WPA-Key on the touch screen you can either use a USB-Keyboard or edit the config before inserting the SD-card:

The file /etc/wpa_supplicant.conf should look like this (for a WPA2 network):

`ctrl_interface=/var/run/wpa_supplicant`   
`update_config=1`  

`network={`  
    `    ssid="YOUR_WLAN_SSID"`  
    `    psk="YOUR_KEY_IN_PLAIN_TEXT"`  
`}`  

Another option is to just replace /etc/wpa_supplicant.conf (either on the TXT or in the rootfs.tar right after building or in your build environment)

## FT-GUI-Hints 
RoboPro-Programs can be downloaded to the TXT and run there without starting the FT-GUI! However, (currently) no output of the program will be shown even if you select the download mode. To see the output, start FT-GUI before downloading the program.  
Attention: No display output will be shown in "Online Mode" of RoboPro - this is a problem of the FT-GUI itself and also appears on the unmodified TXT.
