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

# Installation Procedure

## HDD Boot
Like with most Buffalo devices the bootloader scans the “Partition #1” on each drive looking for an ext3 filesystem with the appropriate boot files to load.

The build process generates `disk.img` which can be written directly to a sata disk via USB adapter etc as well as a `rootfs.ext3` and `boot.ext3` which can be written to a drive with appropriate partitions if you want to make manual partition adjustments. 

```
# dd if=output/images/disk.img of=/dev/sdx bs=4k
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

```

Now you should be able to remove the boot drive and have it boot from the NAND.

You can repeat these steps to update the image in the future.
