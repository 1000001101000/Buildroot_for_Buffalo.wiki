# Installation Procedure

## Specify Device
To select the target device run `make menuconfig` then input the name of the model's device-tree (without the file extension) into `kernel->In-tree Device Tree Source file names`
 
![image](https://github.com/user-attachments/assets/68d1f64f-bdba-4db0-9c05-ff0bdb9a8e6a)


## USB Boot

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
mtd2: 20000000 00020000 "ubifs"
```

```
# mkdir /mnt/install
# mount -o loop /boot/rootfs.squashfs /mnt/install/
# ubiattach -m 2
UBI device number 0, total 4088 LEBs (519077888 bytes, 495.0 MiB), available 0 LEBs (0 bytes), LEB size 126976 bytes (124.0 KiB)
# mkfs.ubifs -v -d /mnt/install/ /dev/ubi0_0 
mkfs.ubifs
        root:         /mnt/install/
        min_io_size:  2048
        leb_size:     126976
        max_leb_cnt:  4044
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
        main_lebs:    2649
        gc lebs:      1
        index lebs:   40
        leb_cnt:      2660
        UUID:         FB095A4C-DFE9-4074-A3CB-E429BC095658
Success!
# umount /mnt/install 
# mount /dev/ubi0_0 /mnt/install/
# cp -v /boot/*.buffalo /mnt/install/
'/boot/initrd.buffalo' -> '/mnt/install/initrd.buffalo'
'/boot/uImage.buffalo' -> '/mnt/install/uImage.buffalo'
```

```
```

