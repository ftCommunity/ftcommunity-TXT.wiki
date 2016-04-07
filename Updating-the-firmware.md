# Fetch latest changes and make a new build
To fetch changes from the main git repository of ftcommunity-TXT, you have to update your local copy of the repository and then rebuilt the firmware package. (This will be a lot quicker than the initial build, as only the changes will be downloaded and only changed parts will be recompiled).
## Updating the local clone of the git-repository
Change to the directory with the local copy of the repository, then download and integrate the changes:  
``````````cd ~/ftcommunity-TXT`````````` (or wherever else it might be located; this is the path if you followed this wiki from start.)  
``````````git pull``````````
## Re-building the ftcommunity-TXT-firmware
``````````make fischertechnik_TXT_defconfig  ``````````  
``````````make  ``````````

*Note: If the system doesn't work try running
``````````make clean  ``````````  
before continuing with   
``````````make fischertechnik_TXT_defconfig  ``````````  
``````````make  ``````````  
Be aware that in this case the entire system will be rebuilt - which takes a while (for orientaion: ~4hrs on my 2nd generation Intel Core i5 mobile with 2.5 GHz using Ubuntu in a VirtualBox environment)

# Transfering the build output to the SD-Card    
... without removing the card from the TXT!
 
Important: Start up the TXT-community-firmware.

1. From a terminal on your build-system:  
    Change to the directory with the local copy of the repository, then  
    Replace the root fs of the running TXT (yup, that's possible in this case...)  
 
    ```cd ~/ftcommunity-TXT``` (or wherever else it might be located; this is the path if you followed this tutorial)  
    ```cat output/images/rootfs.tar | ssh root@192.168.178.26 tar xvf - -C /```  
    When prompted for the password: enter ```root```    

1. On the TXT  
    *eg. by logging on to the TXT via ssh from another termial on your build system:*  
    ```ssh root@192.168.178.26```  
    1. Create a mount point (needs to be done only once)  
        ```mkdir /boot```  
    1. Mount the boot-partition of the SD-Card:  
        ```mount -t vfat /dev/mmcblk0p1 /boot```  

1. From the terminal on your build-system:   
    Copy am335x-kno_txt.dtb and uImage to the boot-partition just mounted:  
    ```scp output/images/am335x-kno_txt.dtb root@192.168.178.26:/boot```    
    ```scp output/images/uImage root@192.168.178.26:/boot```  

1. On the TXT  
    Unmount the boot-partition:  
    ```umount /boot```  

1. Restart the TXT with a long-press on the button  

