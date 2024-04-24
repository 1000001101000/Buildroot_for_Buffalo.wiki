# Summary
Profile for building a custom firmware image which can be booted via hard drive or installing to the onboard NAND.

This process requires modifying uboot variables. This can be done safely using the front serial console.

# Details

Notes
* Based on the Linux 3.10 kernel and Buffalo’s open source patches
* Uses the OpenRC init system
* Supports >16TB volumes
* configured for wider binary compatibility than stock firmware allowing docker/container support etc
* Adds out-of-tree driver to support r8156 2.5GBe USB3 NICs
* 

Warnings
* Using an older kernel like this mean’s using the filesystem’s of that era. I recommend using XFS since EXT4 and BTRFS were much less mature back then.
* I’ve included the patches/etc to make ZFS compile and run… however, the ZFS project doesn’t recommend using it on 32-bit systems much less with my sketchy patches. I don’t recommend using it beyond for experimentation.

# Installation Procedure

## HDD Boot
When Like with most Buffalo devices the bootloader scans the “Partition #1” on each drive looking for an ext3 filesystem with the appropriate boot files to load.

The build process generates `rootfs.ext3` and `boot.ext3` which can be written to a drive with appropriate partitions.
```
# gdisk /dev/sdc
GPT fdisk (gdisk) version 1.0.9

Partition table scan:
  MBR: not present
  BSD: not present
  APM: not present
  GPT: not present

Creating new GPT entries in memory.

Command (? for help): n
Partition number (1-128, default 1): 
First sector (34-31277198, default = 2048) or {+-}size{KMGTP}: 
Last sector (2048-31277198, default = 31277055) or {+-}size{KMGTP}: +1G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

Command (? for help): n
Partition number (2-128, default 2): 
First sector (34-31277198, default = 2099200) or {+-}size{KMGTP}: 
Last sector (2099200-31277198, default = 31277055) or {+-}size{KMGTP}: +5G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

Command (? for help): p
Disk /dev/sdc: 31277232 sectors, 14.9 GiB
Model: SSD U100 16G    
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): B5F2CC3A-1123-4000-8087-97236AF9564C
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 31277198
Partitions will be aligned on 2048-sector boundaries
Total free space is 18694253 sectors (8.9 GiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048         2099199   1024.0 MiB  8300  Linux filesystem
   2         2099200        12584959   5.0 GiB     8300  Linux filesystem

Command (? for help): w

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!

Do you want to proceed? (Y/N): y
OK; writing new GUID partition table (GPT) to /dev/sdc.
The operation has completed successfully.
```
```
# dd if=output/images/boot.ext3 of=/dev/sdc1 bs=4k
131072+0 records in
131072+0 records out
536870912 bytes (537 MB, 512 MiB) copied, 14.3461 s, 37.4 MB/s

# dd if=output/images/rootfs.ext3 of=/dev/sdc2 bs=4k
262144+0 records in
262144+0 records out
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 28.7101 s, 37.4 MB/s
```

These devices typically default to booting from NAND. You can temporarily make it boot from HDD by holding the FUNCTION button during boot.

To make HDDBOOT the default permanently modify the bootorder variable in uboot:
```
ALPINE_DB> printenv bootorder
bootorder=ubiboot fastboot hddboot hddboot
ALPINE_DB> setenv bootorder "hddboot customboot ubiboot fastboot"
ALPINE_DB> printenv bootorder                                    
bootorder=hddboot customboot ubiboot fastboot
ALPINE_DB> saveenv
Saving Environment to SPI Flash...
SF: Detected MX25U12835F with page size 256 Bytes, erase size 4 KiB, total 16 MiB
Erasing SPI flash...Writing to SPI flash...done
Valid environment: 1
ALPINE_DB> 

```

## NAND Boot
```
```