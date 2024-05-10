# Summary
Custom firmware image for the LS700 which can be booted into from a USB device using the serial console or flashed to the onboard eMMC.


# Details

# Installation Procedure

## Boot from USB
Write the boot and rootfs images to a suitably formatted USB device:

```
$ sudo gdisk /dev/sdb
GPT fdisk (gdisk) version 1.0.9

Partition table scan:
  MBR: not present
  BSD: not present
  APM: not present
  GPT: not present

Creating new GPT entries in memory.

Command (? for help): n
Partition number (1-128, default 1): 
First sector (34-15155166, default = 2048) or {+-}size{KMGTP}: 
Last sector (2048-15155166, default = 15153151) or {+-}size{KMGTP}: +1G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

Command (? for help): n
Partition number (2-128, default 2): 
First sector (34-15155166, default = 2099200) or {+-}size{KMGTP}: 
Last sector (2099200-15155166, default = 15153151) or {+-}size{KMGTP}: +5G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

Command (? for help): p
Disk /dev/sdb: 15155200 sectors, 7.2 GiB
Model: TransMemory     
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): 3C63F106-983C-4290-B7ED-191DCB492D66
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 15155166
Partitions will be aligned on 2048-sector boundaries
Total free space is 2572221 sectors (1.2 GiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048         2099199   1024.0 MiB  8300  Linux filesystem
   2         2099200        12584959   5.0 GiB     8300  Linux filesystem

Command (? for help): w

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!

Do you want to proceed? (Y/N): y
OK; writing new GUID partition table (GPT) to /dev/sdb.
The operation has completed successfully.
```

```
$ sudo dd if=output/images/boot.fat32 of=/dev/sdb1 bs=4k
75008+0 records in
75008+0 records out
307232768 bytes (307 MB, 293 MiB) copied, 56.4163 s, 5.4 MB/s
```

```
$ sudo dd if=output/images/rootfs.ext3 of=/dev/sdb2 bs=4k
262144+0 records in
262144+0 records out
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 176.703 s, 6.1 MB/s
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
fatload usb 0:1 $kernel_loadaddr Image.gz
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




