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

```

```
```

