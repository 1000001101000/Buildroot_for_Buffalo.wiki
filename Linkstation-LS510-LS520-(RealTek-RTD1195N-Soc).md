

```
usb start
fatload usb 0:1 $kernel_loadaddr uimage-generic.buffalo
fatload usb 0:1 $fdt_loadaddr rtd-119x-nas-rescue.dtb
fatload usb 0:1 $rootfs_loadaddr uInitrd-generic.buffalo
bootm $kernel_loadaddr $rootfs_loadaddr $fdt_loadaddr
```

```
# mkdir /mnt/install
# mount -o loop /boot/rootfs.squashfs /mnt/install/
# cat /proc/mtd 
dev:    size   erasesize  name
mtd0: 01d20000 00020000 "Partition_000"
mtd1: 0d620000 00020000 "/"
mtd2: 0f340000 00020000 "disc"
# ubiformat /dev/mtd1
ubiformat: mtd1 (nand), size 224526336 bytes (214.1 MiB), 1713 eraseblocks of 131072 bytes (128.0 KiB), min. I/O size 2048 bytes
libscan: scanning eraseblock 1712 -- 100 % complete  
ubiformat: 1537 eraseblocks have valid erase counter, mean value is 344
ubiformat: 134 eraseblocks are supposedly empty
ubiformat: warning!: 42 of 1713 eraseblocks contain non-UBI data
ubiformat: continue? (y/N) y
ubiformat: warning!: only 1537 of 1713 eraseblocks have valid erase counter
ubiformat: mean erase counter 344 will be used for the rest of eraseblock
ubiformat: continue? (y/N) y
ubiformat: use erase counter 344 for all eraseblocks
ubiformat: formatting eraseblock 1712 -- 100 % complete  
# ubiattach -m 1
UBI device number 0, total 1713 LEBs (217509888 bytes, 207.4 MiB), available 1670 LEBs (212049920 bytes, 202.2 MiB), LEB size 126976 bytes (124.0 KiB)
# ubimkvol /dev/ubi0 -m -N rootfs
Set volume size to 212049920
Volume ID 0, size 1670 LEBs (212049920 bytes, 202.2 MiB), LEB size 126976 bytes (124.0 KiB), dynamic, name "rootfs", alignment 1
# mkfs.ubifs -v -d /mnt/install/ /dev/ubi0_0
mkfs.ubifs
        root:         /mnt/install/
        min_io_size:  2048
        leb_size:     126976
        max_leb_cnt:  1670
        output:       /dev/ubi0_0
        jrn_size:     8388608
        reserved:     0
        compr:        lzo
        keyhash:      r5
        fanout:       8
        orph_lebs:    1
        space_fixup:  0
        selinux file: (null)
        super lebs:   1
        master lebs:  2
        log_lebs:     5
        lpt_lebs:     2
        orph_lebs:    1
        main_lebs:    1603
        gc lebs:      1
        index lebs:   25
        leb_cnt:      1614
        UUID:         EC49E451-3FAB-4773-8707-EEA423D695D4
Success!
```