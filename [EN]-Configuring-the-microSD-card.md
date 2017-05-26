# Before you start

... you need a micro SD card. 

The size of the SD card is not that important, anything from 1 GB upward will do fine for the TXT-Community-Firmware. The firmware itself needs less than 100MB at the moment, any extra space can be used for your programs and/or data. Very big SD cards (64GB and upward) may be problematic if they are formatted with a different file system than plain old FAT32 (e.g. XFAT or NTFS), because the TXT bootloader can only boot from a FAT32 file system. 

SD card speed is a little bit more important. A very slow SD card can slow down the TXT-Community-Firmware noticeably, especially when the "Simple Layout" is used for installation. If you have to choose between SD card size and speed, go for speed.


***
### Note for manual builds in 2017
For all manual builds after December 26, 2016, the installation process has changed. Please use a plain SD-card of up to 32GB (more precisely: one that is formatted with FAT32) and follow the instructions for the "Simple Layout" below. 

The Wiki will be updated only after a new release is published.
If you are building the firmware yourself and require further information on the new structure of the SD-Card, please see https://forum.ftcommunity.de/viewtopic.php?f=33&t=3903 for details (German only, unfortunately). 
***


# Overview
As of May 2nd, 2016 (and until December 26, 2016, i.e. mainly for the downloadable release 0.9.2), two options are available to install the TXT-Community-Firmware on the SD-card. We call them _Simple Layout_ and _Advanced Layout_.

- The Simple Layout 
    - can easily be set up by just copying three files to any SD card as it is shipped from the factory; i.e. having one big partition formatted with the FAT32 file system.
    - All data written when using the community-Firmware (apps, configuration, ...) is stored in separate folders on the card and can easily be accessed on Windows (and basically any other major OS with access to a SD card reader).
    - Potential disadvantages of the *Simple Layout* are (apparently) that it is a little slower (I didn't notice, to be honest) and that it is less robust regarding hard power-offs (i.e. just unplugging instead of shutting down using a longer push of the power-button)

- The Advanced Layout 
    - uses two partitions on the SD card (which need some effort to create)
    - doesn't store all configuration on the easily accessible FAT-portion of the SD card
    - is more robust against sudden power losses
 
**If you are uncertain what to choose: Pick the Simple Layout.**  
Hint: Please make sure to always shut down the TXT using the blue button by pressing it until the text "Shutting down..." is shown in the display. If you just cut the power, the community-firmware files might get corrupted. Although this will never hurt the default Fischertechnik firmware, the community-firmware might not boot anymore until you reinstall it. 

## "Simple Layout" of SD card

Download the [zip file of the latest release](https://github.com/ftCommunity/ftcommunity-TXT/releases/latest). At the time of writing this is [ftcommunity-txt-0.9.2.zip](https://github.com/ftCommunity/ftcommunity-TXT/releases/download/v0.9.2/ftcommunity-txt-0.9.2.zip).

Unzip the contents to an empty micro SD card. Afterwards the following three files should be on the card:  
- uImage
- am335x-kno_txt.dtb
- rootfs.img

Now put the SD card into your TXT and switch it on.

## "Advanced Layout" of SD-card
Overview: You need an empty micro SD card for the ftcommunity firmware. Create two partitions on the SD card. The first partition should be about 20-40 MB in size and must be formatted as FAT, the second partition can use the rest of the available space on the SD card and must be formatted as ext4.

For these steps, you have to make the micro SD card accessible in the virtual machine. When using VirtualBox this can be done in the menu of the VirtualBox window: “Devices” -> “USB” -> Name of your USB-Cardreader. The SD-card will then be made available on the guest system.

### Partitioning the micro SD card
First, you need to find out the device name of the SD card after it was recognized by your linux system. (Note: We’re looking for the device name here, not the mount point. The device name usually begins with /dev. On a physical system the card could be accessed via /dev/sdf, on other systems it might be /dev/mmcblk0

#### Finding the device name and getting the device ready
If – as on current Versions of Ubuntu – the partition(s) on the SD card are mounted automatically after the card is recognized, try the command  
``````````mount  ``````````  
to list all mount points and device names. At the bottom of the list you should find the entry for the SD card, beginning with the device name.

For the next steps, you have to unmount it first:  
``````````umount /your/mountpoint``````````

in my case, for Ubuntu the command was  
``````````umount /media/[username]/[cardname]``````````

To double-check (and if ``````````mount `````````` doesn't show an entry for your SD-card) try
 
``````````lsblk  ``````````   

to show a list of block devices - you can try to identify your SD-card by its size.
The device name we're looking for is the one on the top level without any lines infront of it.

#### Structuring the card as required
**Attention: The following steps will erase all data on the device /dev/sdf. So make sure you really got the right device.**  
*Note: In the below commands 'parted' uses the switch 'ext2' while mkfs refers to 'ext4'. This is correct: parted uses the switch ext2 to create a partition for (any) ext-based filesystem, the actual formatting with the desired ext4 is done by mkfs.ext4.*

``````````sudo parted /dev/sdf mklabel msdos``````````

``````````sudo parted -a optimal /dev/sdf mkpart primary fat32 1MB 33MB``````````

``````````sudo parted -a optimal /dev/sdf mkpart primary ext2 34MB 100%``````````

``````````sudo parted /dev/sdf set 1 boot on``````````

``````````sudo mkfs.vfat -n BOOT /dev/sdf1``````````

``````````sudo mkfs.ext4 -L ROOT /dev/sdf2``````````

### Copying the files to the micro SD card
Now, copy the files Image and am335x-kno_txt.dtb from the [latest zip file](https://github.com/ftCommunity/ftcommunity-TXT/releases) to the first partition (note the 1 appended to the device name) of the SD card: 
 
``````````sudo mount /dev/sdf1 /mnt``````````

``````````sudo cp uImage am335x-kno_txt.dtb /mnt/``````````

``````````sudo umount /mnt``````````

Finally, unpack the latest rootfs-X.X.tar.bz2 from the [releases](https://github.com/ftCommunity/ftcommunity-TXT/releases) to the second partition (note the 2 appended to the device name) on the SD card:

``````````sudo mount /dev/sdf2 /mnt``````````

``````````sudo tar xvf rootfs-0.9.tar.bz2 -C /mnt/``````````

``````````sudo umount /mnt``````````
