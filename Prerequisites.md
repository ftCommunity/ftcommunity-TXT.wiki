To follow this guide, you need 

* A network connection to the TXT:
    * USB-based network connection: IP 192.168.7.2
    * WLAN connection: IP 192.168.8.2
        * WLAN might need to be switched on first: “Settings” -> “Network” -> WLAN Setup
        * in this mode, the TXT serves as an access point
        * the network SSID is the name of the TXT displayed on the main screen
        * the WPA-Key can be found in the menu “Settings” -> “Network” -> WLAN Setup
    * BT-based network connection IP 192.168.9.2 (I haven’t tried this…)
        * BT needs to be switched on first: “Settings” -> “Network”

* A ssh-client to connect to the TXT
        * on Windows try PuTTY (http://www.chiark.greenend.org.uk/~sgtatham/putty/download.htm)
        * on iOS eg. “Serverauditor” could be used

* A Linux-System with at least 9 GB free hard disk space (as well as a fast CPU and a fast internet connection)
    The following how-to is based on Ubuntu, but should work on other distributions as well (the commands to install missing packages git and mercurial might differ).

