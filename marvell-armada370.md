# Installation Procedure

## Specify Device
To select the target device run `make menuconfig` then input the name of the model's device-tree (without the file extension) into `kernel->In-tree Device Tree Source file names`
 
![image](https://github.com/user-attachments/assets/1d693aee-1781-4b02-8176-92a5ea5071b2)


## HDD Boot
Like with most Buffalo devices the bootloader scans the “Partition #1” on each drive looking for an ext3 filesystem with the appropriate boot files to load. These devices all default to booting from SATA so booting the new image should be as easy as writing the image to a disk and loading it into the device.

The build process generates `disk.img` which can be written directly to a sata disk via USB adapter etc as well as a `rootfs.ext3` and `boot.ext3` which can be written to a drive with appropriate partitions if you want to make manual partition adjustments or use raid (more on that later). 

```
# dd if=output/images/disk.img of=/dev/sdx bs=4k
262144+0 records in
262144+0 records out
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 28.7101 s, 37.4 MB/s
```


## NAND Boot
For devices that have onboard NAND (usually the ones that were sold without drives) it's relatively easy to set these up to use the onboard NAND to hold the OS. This is because the devices come configured to boot from NAND if HDDBOOT fails, we just need to replace the stock recovery OS and boot files with our custom ones. 

first make sure the NAND partitions show up and have the expected device names:
``` 
# cat /proc/mtd 
dev:    size   erasesize  name
mtd0: 000f0000 00010000 "u-boot"
mtd1: 00010000 00010000 "u-boot-env"
mtd2: 02000000 00020000 "boot"
mtd3: 1e000000 00020000 "rootfs"
```
start by mounting the boot volume and copy in the new boot files:
```
# ubiattach -m 2
UBI device number 0, total 256 LEBs (32505856 bytes, 31.0 MiB), available 0 LEBs (0 bytes), LEB size 126976 bytes (124.0 KiB)
# mkdir /mnt/boot/
# mount /dev/ubi0_1 /mnt/boot
# cp -v /boot/*.buffalo /mnt/boot/
'/boot/initrd.buffalo' -> '/mnt/boot/initrd.buffalo'
'/boot/uImage.buffalo' -> '/mnt/boot/uImage.buffalo'
# umount /mnt/boot/
```

```
# mkdir /mnt/install
# mount -o loop /boot/rootfs.squashfs /mnt/install/
# ubiattach -m 3
UBI device number 1, total 3832 LEBs (486572032 bytes, 464.0 MiB), available 0 LEBs (0 bytes), LEB size 126976 bytes (124.0 KiB)
# mkfs.ubifs -v -d /mnt/install /dev/ubi1_1 
mkfs.ubifs
        root:         /mnt/install/
        min_io_size:  2048
        leb_size:     126976
        max_leb_cnt:  3790
        output:       /dev/ubi1_1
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
        main_lebs:    2795
        gc lebs:      1
        index lebs:   41
        leb_cnt:      2806
        UUID:         779A2028-19D8-4092-9A98-DC8C13BF8D86
Success!
# umount /mnt/install
```

