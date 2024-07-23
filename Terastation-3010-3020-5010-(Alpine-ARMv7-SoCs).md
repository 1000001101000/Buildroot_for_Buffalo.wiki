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
```
U-Boot 2015.01-alpine_db-1.65.1-00016-g08d77f3-dirty-HAL (Oct 30 2020 - 13:27:11)

I2C:   ready
DRAM:  4 GiB

   _
  /_\  _ __  _ __   __ _ _ __  _   _ _ __ _ __   __ _
 //_\\| '_ \| '_ \ / _` | '_ \| | | | '__| '_ \ / _` |
/  _  \ | | | | | | (_| | |_) | |_| | |  | | | | (_| |
\_/ \_/_| |_|_| |_|\__,_| .__/ \__,_|_|  |_| |_|\__,_|
   __       _           |_|
  / /  __ _| |__  ___
 / /  / _` | '_ \/ __|
/ /__| (_| | |_) \__ \
\____/\__,_|_.__/|___/
               ___             _
 /\ /\        / __\ ___   ___ | |_
/ / \ \_____ /__\/// _ \ / _ \| __|
\ \_/ /_____/ \/  \ (_) | (_) | |_
 \___/      \_____/\___/ \___/ \__|

eeprom_per_device_init: no valid information found!
power_init_board: EEPROM per device information is not valid - using defaults!
SF: Detected MX25U12835F with page size 256 Bytes, erase size 4 KiB, total 16 MiB
Board config ID: ts5x10_buffalo_rev1.0
SF: Detected MX25U12835F with page size 256 Bytes, erase size 4 KiB, total 16 MiB
dt_based_init_serdes_params: serdes_init NAS_PID=0x2034
dt_based_init_pcie_params_port: PCIe port 2 initialization node not found - assuming gen3x4!
NAND:  1024 MiB
SF: Detected MX25U12835F with page size 256 Bytes, erase size 4 KiB, total 16 MiB
  00:00.0     - 1c36:0002 - Network controller
  00:01.0     - 1c36:0001 - Network controller
  00:03.0     - 1c36:0001 - Network controller
  00:04.0     - 1c36:0011 - Cryptographic device
  00:05.0     - 1c36:0021 - Base system peripheral
  00:08.0     - 1c36:0031 - Mass storage controller
  00:09.0     - 1c36:0031 - Mass storage controller
PCIE_0: Link up. Speed 5GT/s Width x1
  01:00.0     - 1912:0014 - Serial bus controller
pci_init_board_external: PCIE_2 no link found
In:    serial
Out:   serial
Err:   serial
SF: Detected MX25U12835F with page size 256 Bytes, erase size 4 KiB, total 16 MiB
- Function switch: 0 - 
- rescue mode boot -
Net:   al_eth0, al_eth1, al_eth3 [PRIME]
Hit any key to stop autoboot:  0 
###############
## hddboot
###############
```

To make HDDBOOT the default permanently modify the bootorder variable in uboot:
```
ALPINE_DB> printenv bootorder
bootorder=ubiboot fastboot hddboot hddboot
ALPINE_DB> setenv bootorder "hddboot ubiboot fastboot"
ALPINE_DB> printenv bootorder                                    
bootorder=hddboot ubiboot fastboot
ALPINE_DB> saveenv
Saving Environment to SPI Flash...
SF: Detected MX25U12835F with page size 256 Bytes, erase size 4 KiB, total 16 MiB
Erasing SPI flash...Writing to SPI flash...done
Valid environment: 1
ALPINE_DB> 

```

## NAND Boot
Once you test out the image via HDDBOOT you can write it to the NAND and boot from it that way.

Note: the `ubifsload` commands were added in a later firmware version of these devices, if it is not present update the devices firmware before proceeding. 

There appear to be a few variations of these devices, some of which have a different NAND chip, these steps should work for them all by letting the UBI utilities handle detecting proper settings on the fly.


To write the rootfs using the included squashfs copy to mtd5 (overwriting the recovery copy of the stock rootfs)
```
# mkdir /mnt/install
# mount -o loop /boot/rootfs.squashfs /mnt/install/
# ubiformat /dev/mtd5
ubiformat: mtd5 (nand), size 868220928 bytes (828.0 MiB), 6624 eraseblocks of 131072 bytes (128.0 KiB), min. I/O size 2048 bytes
libscan: scanning eraseblock 6623 -- 100 % complete  
ubiformat: 6624 eraseblocks have valid erase counter, mean value is 4
ubiformat: formatting eraseblock 6623 -- 100 % complete
# ubiattach -m 5  
UBI device number 0, total 6624 LEBs (841089024 bytes, 802.1 MiB), available 6460 LEBs (820264960 bytes, 782.2 MiB), LEB size 126976 bytes (124.0 KiB)
# ubimkvol /dev/ubi0 -m -N rootfs
Set volume size to 820264960
Volume ID 0, size 6460 LEBs (820264960 bytes, 782.2 MiB), LEB size 126976 bytes (124.0 KiB), dynamic, name "rootfs", alignment 1
# mkfs.ubifs -v -d /mnt/install/ /dev/ubi0_0 
mkfs.ubifs
        root:         /mnt/install/
        min_io_size:  2048
        leb_size:     126976
        max_leb_cnt:  6460
        output:       /dev/ubi0_0
        jrn_size:     8388608
        reserved:     0
        compr:        lzo
        keyhash:      r5
        fanout:       8
        orph_lebs:    1
        space_fixup:  0
        selinux file: (null)
mkfs.ubifs: UBI volume is not empty.  Format anyways? (y/N) y
        super lebs:   1
        master lebs:  2
        log_lebs:     5
        lpt_lebs:     2
        orph_lebs:    1
        main_lebs:    2797
        gc lebs:      1
        index lebs:   40
        leb_cnt:      2808
        UUID:         0FC72AA7-8719-45F9-B3F4-CE1692DD15FA
Success!
```
Then boot back into uboot, create the custom boot command and put it after HDDBOOT in the boot order:
```
ALPINE_DB> setenv customboot 'setenv boot_from ubi;run bootargsbnas;setenv bootargs ubi.mtd=5 root=ubi0 rootfstype=ubifs pci=pcie_bus_perf console=ttyS0,115200 panic=5 ${buffaloargs};setenv mtdids nand0=nand_flash;setenv mtdparts mtdparts=nand_flash:196M(mask),828M(rootfs);ubi part nand0,1;ubifsmount ubi0;ubifsload $loadaddr boot/${kernel_filename};ubifsload $loadaddr_dt boot/{dt_filename};fdt addr $loadaddr_dt;bootm $loadaddr - $fdtaddr'
ALPINE_DB> printenv bootorder
bootorder=hddboot ubiboot fastboot
ALPINE_DB> setenv bootorder "hddboot customboot ubiboot fastboot"
ALPINE_DB> printenv bootorder                                    
bootorder=hddboot customboot ubiboot fastboot
ALPINE_DB> saveenv
Saving Environment to SPI Flash...
SF: Detected MX25U12835F with page size 256 Bytes, erase size 4 KiB, total 16 MiB
Erasing SPI flash...Writing to SPI flash...done
Valid environment: 2
```
Now you should be able to remove the boot drive and have it boot from the NAND.

You can repeat these steps to update the image in the future.
