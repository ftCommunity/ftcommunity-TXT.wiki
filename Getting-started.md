The following assumes that the TXT is running the ftcommunity-TXT firmware!

## Establishing a connection to the TXT
* Linking the TXT to an existing WiFi Network
    * In the launcher, tap on the WiFi-App and enter your credentials
    * In the launcher, tap on the NetInfo-App and select wlan0 in the drop-down menu on top to find out the IP-Address of your TXT
* Connecting via USB
tbd
* Connecting via Bluetooth
tbd

## Connecting to the TXT 
There are several options to interact with the TXT.:

* SSH (eg. using PuTTY) and sFTP (eg. using FileZilla)
    * Host: [Your TXT IP - see above]
    * Username: ftc
    * Password: ftc
* Web-Browser
    In addition to showing the apps (which are also listed on the TXT's main screen) the web interface allows you to upload your own apps to the TXT
    * Address: http://[Your TXT IP - see above]  
    The web-infterface currently looks somewhat like this:  
    ![](www_main.jpeg)

## Finding the apps in the file system
The apps shown in the launcher are located here:  
`/opt/ftc/apps`  
 