# Summary
Custom firmware image for the LS700 which can be booted into from a USB device using the serial console or flashed to the onboard eMMC.


# Details

# Installation Procedure

## Boot from USB
Write the disk image to a USB device. In my testing only a few of my USB drives are actually recognized by the device and I haven't been able to determine a pattern. If one doesn't work it's worth trying again with a different one. 

```
$ sudo dd if=output/images/disk.img of=/dev/sdx bs=4k
363520+0 records in
363520+0 records out
1488977920 bytes (1.5 GB, 1.4 GiB) copied, 0.428306 s, 3.5 GB/s
```

Insert the USB3 port and hold the "Function" button on the front when powering on the device to have the device attempt a USB recovery boot and boot the new image.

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








