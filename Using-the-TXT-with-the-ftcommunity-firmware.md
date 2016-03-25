## Run the ftcommunity firmware
Switch off the TXT, insert the SD card with the ftcommunity firmware in the SD card slot and restart the TXT. If you see the note "community edition" on the bootup splash screen, the ftcommunity firmware is running.

The ftcommunity firmware enables ssh login via USB by default, network settings for USB are the same as with the original firmware: The TXT has address 192.168.7.2, the host computer has address 192.168.7.1. On most systems, the host computer address should be set up automatically when you connect the USB cable.

You can log in to the TXT either via serial console or using ssh. 

In both cases, the user name is "ftc". By default, the ftc user can log in without a password. It is strongly recommended to set a password (using passwd) for the ftc user when you first log in.

After setting a password, the ftc user may use sudo to execute commands as root.

## Switch back to original firmware
Shut down the TXT and remove the SD card with the ftcommunity firmware. On the next start, the TXT will boot the original Fischertechnik firmware.