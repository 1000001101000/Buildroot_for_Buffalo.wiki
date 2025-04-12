# Summary
Custom firmware image for the LS700 which can be booted into from a USB device using the serial console or flashed to the onboard eMMC.


# Details

# Installation Procedure

## Boot from USB
Write the disk image to a USB device. 

```
$ sudo dd if=output/images/disk.img of=/dev/sdx bs=4k
363520+0 records in
363520+0 records out
1488977920 bytes (1.5 GB, 1.4 GiB) copied, 0.428306 s, 3.5 GB/s
```

Connect to the serial console and interrupt a normal boot by pressing 'ESC'

```
Checking default environment
Hit Esc or Tab key to enter console mode or rescue linux:  0 
Press Esc Key

Enter console mode, disable watchdog ...

Buffalo> 
```
Plug in the USB device and boot by loading the boot files into memory and booting with "booti"
```
usb start
fatload usb 0:1 $rootfs_loadaddr initrd.gz
fatload usb 0:1 $fdt_loadaddr rtd1619-ls710.dtb
fatload usb 0:1 $kernel_loadaddr Image
booti $kernel_loadaddr - $fdt_loadaddr
```

```
 * Starting /etc/init.d/S79r8152
 [ ok ]
 * Starting /etc/init.d/S79ubootenv
 [ ok ]
 * Starting /etc/init.d/S80dhcp-relay
 [ ok ]
 * Starting /etc/init.d/S80dhcp-server
 [ ok ]
 * Starting /etc/init.d/S91smb
 [ ok ]
 * Starting /etc/init.d/S99at
 [ ok ]

Welcome to Buildroot
buildroot login: 

```

## Make persistent by writing to eMMC
NOTE: messing with the eMMC could probably brick your device. Typos or incomplete copy/paste of the commands below could have irreversible effects. Please be careful.

On my device the stock firmware was taking up about 1.5G of the 4GB onboard eMMC so it was pretty easy to partition some of the free space and write the new OS image to it:

```
```

Shutdown the device, remove the USB (it now has the same UUIDs as the onboard copy) and boot into the new environment.








