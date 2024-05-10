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
NOTE: messing with the eMMC could probably brick your device. Typos or incomplete copy/paste of the commands below could have irreversible effects. Please be careful.

On my device the stock firmware was taking up about 1.5G of the 4GB onboard eMMC so it was pretty easy to partition some of the free space and write the new OS image to it:
```
# gdisk /dev/mmcblk0
GPT fdisk (gdisk) version 1.0.9.1

Partition table scan:
 MBR: protective
 BSD: not present
 APM: not present
 GPT: present

Found valid GPT with protective MBR; using GPT.

Command (? for help): p
Disk /dev/mmcblk0: 7405568 sectors, 3.5 GiB
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): E2A01E63-E4C4-421A-842C-EA050655866B
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 7405534
Partitions will be aligned on 1024-sector boundaries
Total free space is 5046205 sectors (2.4 GiB)

Number  Start (sector)    End (sector)  Size       Code  Name
  1          262144          263167   512.0 KiB   8300  primary
  2          263168          264191   512.0 KiB   8300  primary
  3          264192          266239   1024.0 KiB  8300  primary
  4          266240          395263   63.0 MiB    8300  primary
  5          395264          524287   63.0 MiB    8300  primary
  6          524288         2621439   1024.0 MiB  8300  primary

Command (? for help): n
Partition number (7-128, default 7):  
First sector (34-7405534, default = 2621440) or {+-}size{KMGTP}:  
Last sector (2621440-7405534, default = 7404543) or {+-}size{KMGTP}: +2G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300):  
Changed type of partition to 'Linux filesystem'

Command (? for help): p
Disk /dev/mmcblk0: 7405568 sectors, 3.5 GiB
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): E2A01E63-E4C4-421A-842C-EA050655866B
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 7405534
Partitions will be aligned on 1024-sector boundaries
Total free space is 851901 sectors (416.0 MiB)

Number  Start (sector)    End (sector)  Size       Code  Name
  1          262144          263167   512.0 KiB   8300  primary
  2          263168          264191   512.0 KiB   8300  primary
  3          264192          266239   1024.0 KiB  8300  primary
  4          266240          395263   63.0 MiB    8300  primary
  5          395264          524287   63.0 MiB    8300  primary
  6          524288         2621439   1024.0 MiB  8300  primary
  7         2621440         6815743   2.0 GiB     8300  Linux filesystem

Command (? for help):

```
```
# zcat /boot/rootfs.ext2.gz > /dev/mmcblk0p7 
```

While we're at it, expand to filesystem to the size of the partition
```
# resize2fs /dev/mmcblk0p7  
resize2fs 1.47.0 (5-Feb-2023)
Resizing the filesystem on /dev/mmcblk0p7 to 524288 (4k) blocks.
The filesystem on /dev/mmcblk0p7 is now 524288 (4k) blocks long.
```

Looking at the GPL source of the bootloader I could see where the kernel, initrd, and DTB are supposedly loaded from:
```
ulong emmcblk0p1_addr_1 = 0x08200000;
ulong emmcblk0p1_addr_2 = 0x09200000;
ulong kernelDT_addr = 0x02660000;
ulong kernel_addr = 0x02860000;
```
To confirm I dumped a copy of the eMMC and used binwalk to confirm... The initrd was at a slightly different location
```
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
.....
40239104      0x2660000       Flattened device tree, size: 50542 bytes, version: 17
.....
42336256      0x2860000       uImage header, header size: 64 bytes, header CRC: 0x4C30B3ED, created: 2020-10-27 10:23:14, image size: 5791035 bytes, Data Address: 0x2200000, Entry Point: 0x2200000, data CRC: 0x44541249, OS: Linux, image type: OS Kernel Image, compression type: gzip, image name: "LS700"
......
136315328     0x82001C0       uImage header, header size: 64 bytes, header CRC: 0xD1C70E3C, created: 2021-10-11 05:23:09, image size: 19681452 bytes, Data Address: 0x5000000, Entry Point: 0x5000000, data CRC: 0xC8D97038, OS: Linux, image type: RAMDisk Image, compression type: none, image name: "LS700"
....
```

As a further check I dumped the contents at those offsets and verified the contents were what I expected, and to make sure I had a backup just in case. 
```
dd if=/dev/mmcblk0 of=backup.dtb iflag=skip_bytes bs=1M count=2 skip=40239104
2+0 records in
2+0 records out
2097152 bytes (2.1 MB, 2.0 MiB) copied, 0.0295079 s, 71.1 MB/s
# file backup.dtb  
backup.dtb: Device Tree Blob version 17, size=50542, boot CPU=0, string block size=3830, DT structure block size=46528
```
```
# dd if=/dev/mmcblk0 of=backup.kernel iflag=skip_bytes bs=1M count=24 skip=42336256
24+0 records in
24+0 records out
25165824 bytes (25 MB, 24 MiB) copied, 0.321869 s, 78.2 MB/s
# file backup.kernel  
backup.kernel: : u-boot legacy uImage, LS700, Linux/ARM 64-bit, OS Kernel Image (gzip), 5790651 bytes, Fri Jun 16 05:04:56 2023, Load Address: 0X2200000, Entry Point: 0X2200000, Header CRC: 0XD6DF3FAB, Data CRC: 0X7C948216
```
```
# dd if=/dev/mmcblk0 of=backup.initrd iflag=skip_bytes bs=1M count=32 skip=136315328
backup.initrd: u-boot legacy uImage, LS700, Linux/ARM 64-bit, RAMDisk Image (Not compressed), 19683129 bytes, Mon Dec 25 07:59:47 2023, Load Address: 0X5000000, Entry Point: 0X5000000, Header CRC: 0X8CA501CF, Data CRC: 0X2300F013
```

Finally, I wrote the corresponding custom files to those same offsets:
```
# dd of=/dev/mmcblk0 if=/boot/uInitrd-generic.buffalo oflag=seek_bytes bs=1M seek=136315328
1+1 records in
1+1 records out
2093011 bytes (2.1 MB, 2.0 MiB) copied, 0.0643829 s, 32.5 MB/s
# dd of=/dev/mmcblk0 if=/boot/uImage-generic.buffalo oflag=seek_bytes bs=1M seek=42336256
6+1 records in
6+1 records out
6917108 bytes (6.9 MB, 6.6 MiB) copied, 0.182463 s, 37.9 MB/s
# dd of=/dev/mmcblk0 if=/boot/rtd1619-ls710.dtb oflag=seek_bytes bs=1M seek=40239104
0+1 records in
0+1 records out
60782 bytes (61 kB, 59 KiB) copied, 0.00657858 s, 9.2 MB/s
```

Shutdown the device, remove the USB (it now has the same UUIDs as the onboard copy) and boot into the new environment.








