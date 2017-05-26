The Console is available on the TXTs EXT connector. The pinout can be found in the TXTs documentation. You need a USB/serial converter with 3.3V capabilities. Using a 5V (or even a regular +/-12V RS232) cable may damage your TXT. An example setup using a cheap serial USB interface is depicted below.

![Using a cheap USB serial adapter](usb_serial.jpg)

Two 4.7 kohm resistors have been integrated into the RX and TX lines to prevent unwanted current when the USB serial adapter is not powered/connected to USB while the TXT is powered on. This reduces the risk for the TXT even further.

Once connected at 115200 bit/s you should see the boot messages when turning the TXT on without a community firmware SD card in the SD card slot:

```
U-Boot SPL 2013.10 (Dec 18 2014 - 12:54:08)
>>> I2C0 On
Could not probe the EEPROM; something fundamentally wrong on the I2C bus.
Could not get board ID.
>>> setup_dplls vor do_setup_dpll
>>> setup_dplls nach do_setup_dpll
Could not probe the EEPROM; something fundamentally wrong on the I2C bus.
Could not get board ID.
>>> Setting MUX Start
>>> Setting MUX End
Could not probe the EEPROM; something fundamentally wrong on the I2C bus.
Could not get board ID.
>>>TEST LCD-1
LCD-Init_4: 
Could not probe the EEPROM; something fundamentally wrong on the I2C bus.
Could not get board ID.
---> MPU 600 VDD 46 


U-Boot 2013.10 (Dec 18 2014 - 12:54:08)

I2C:   ready
DRAM:  256 MiB
NAND:  128 MiB
MMC:   OMAP SD/MMC: 0, OMAP SD/MMC: 1
Could not probe the EEPROM; something fundamentally wrong on the I2C bus.
Could not get board ID.
Net:   usb_ether

NAND read: device 0 offset 0x700000, size 0x40000
 262144 bytes read: OK
CopyToLcd
LCD Command called
Hit ENTER key to stop autoboot:  0 
gpio: pin 97 (gpio 97) value is 0
gpio: pin 98 (gpio 98) value is 0

NAND read: device 0 offset 0x200000, size 0x500000
 5242880 bytes read: OK

NAND read: device 0 offset 0x80000, size 0x40000
 262144 bytes read: OK
Card did not respond to voltage select!
** Bad device mmc 0 **
UIM SYSFS Node Found at /sys/./devices/kim/install
Starting uim-sysfs daemon.
Populating /dev using udev: done
Initializing random number generator... done.
Starting system message bus: done
Starting network...
ip: can't find device 'usb0'
ip: SIOCGIFFLAGS: No such device
ip: SIOCGIFFLAGS: No such device
Starting sshd: OK
/etc/init.d/S93-am335x-pm-firmware-load: line 4: can't create /sys/devices/ocp.2/44d00000.wkup_m3/firmware/am335x-pm-firmware.bin/loading: nonexistent directory
/etc/init.d/S93-am335x-pm-firmware-load: line 5: can't create /sys/devices/ocp.2/44d00000.wkup_m3/firmware/am335x-pm-firmware.bin/data: nonexistent directory
/etc/init.d/S93-am335x-pm-firmware-load: line 6: can't create /sys/devices/ocp.2/44d00000.wkup_m3/firmware/am335x-pm-firmware.bin/loading: nonexistent directory
Starting bluetooth NAP...
Starting usb g_ether network...
ifdown: interface usb0 not configured
Starting dhcpd...
rm: can't remove '/tmp/dhcp_leases.list': No such file or directory
Internet Systems Consortium DHCP Server 4.1-ESV-R9
Copyright 2004-2014 Internet Systems Consortium.
All rights reserved.
For info, please visit https://www.isc.org/software/dhcp/
Wrote 0 leases to leases file.
Listening on LPF/usb0/00:54:58:54:ff:01/192.168.7.0/30
Sending on   LPF/usb0/00:54:58:54:ff:01/192.168.7.0/30
Listening on LPF/pan0/2e:05:a3:2d:84:c3/192.168.9.0/24
Sending on   LPF/pan0/2e:05:a3:2d:84:c3/192.168.9.0/24
Sending on   Socket/fallback/fallback-net

FT-txt: FT-txt /dev/ttyO0
FT-txt login: 
```
With a community firmware SD card, the boot messages will be slightly different, but you will end up with a login prompt as well.

To get a bootloader console instead of booting linux, press "enter" as soon as you see the "Hit ENTER key to stop autoboot" countdown.