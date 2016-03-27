The following assumes that the TXT is running the ftcommunity-TXT firmware!

# Connecting to the TXT
## Establishing a connection
* Linking the TXT to an existing WiFi Network
    * In the launcher, tap on the WiFi-App and enter your credentials
    * In the launcher, tap on the NetInfo-App and select wlan0 in the drop-down menu on top to find out the IP-Address of your TXT
* Connecting via USB
tbd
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