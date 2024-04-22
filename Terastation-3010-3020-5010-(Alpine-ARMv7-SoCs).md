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

These devices typically default to booting from NAND. You can temporarily make it boot from HDD by holding the FUNCTION button during boot.

To make HDDBOOT the default permanently  

## NAND Boot
```
```