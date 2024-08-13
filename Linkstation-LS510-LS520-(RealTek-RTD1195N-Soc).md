
```
Realtek> bootr u
Start Boot Setup ... 
Wrong Image Format for  command
ERROR: can't get kernel image!
ERROR do_bootm failed!
(Re)start USB...
USB0:   Realtek-ehci: init hccr 18020000 and hcor 18020020 hc_length 32
RTK USB3 phy init
 [00] 40080010 
 [01] a8780110 
 [02] 60460210 
 [03] 27710310 
 [04] b2f50410 
 [05] 2ad70510 
 [06] 00010610 
 [07] 32000710 
 [08] 35920810 
 [09] 325c0910 
 [0a] d6430a10 
 [0b] a9090b10 
 [0c] c0080c10 
 [0d] ff280d10 
 [0e] 20100e10 
 [0f] 80000f10 
 [10] 000c1010 
 [11] 4c001110 
 [12] fc001210 
 [13] 0c811310 
 [14] de011410 
 [15] 00001510 
 [16] 00001610 
 [17] 00001710 
 [18] 00001810 
 [19] 38041910 
 [1a] 12601a10 
 [1b] ff0c1b10 
 [1c] cb1c1c10 
 [1d] a03f1d10 
 [1e] c2001e10 
 [1f] 90001f10 
 [20] d4ff2010 
 [21] aaff2110 
 [22] 00512210 
 [23] db602310 
 [24] 08002410 
 [25] 00002510 
 [26] 00042610 
 [27] 01d62710 
 [28] f8402810 
 [29] 30802910 
 [2a] 30832a10 
 [2b] 20382b10 
 [2c] ffff2c10 
 [2d] ffff2d10 
 [2e] 00002e10 
 [2f] 00002f10 
No power optimization available
Register 2000140 NbrPorts 2
Starting the controller
USB XHCI 1.00
scanning bus 0 for devices... Unknown request , typeReq = 0x200c 
5 USB Device(s) found
       scanning usb for storage devices... Device NOT ready
   Request Sense returned 02 3A 00
2 Storage Device(s) found

1: Hub,  USB Revision 3.0
 - u-boot XHCI Host Controller 
 - Class: Hub
 - PacketSize: 9  Configurations: 1
 - Vendor: 0x0000  Product 0x0000 Version 1.0
   Configuration: 1
   - Interfaces: 1 Self Powered 0mA
     Interface: 0
     - Alternate Setting 0, Endpoints: 1
     - Class Hub
     - Endpoint 1 In Interrupt MaxPacket 8 Interval 255ms

2: Hub,  USB Revision 2.10
 - Generic 4-Port USB 2.0 Hub 
 - Class: Hub
 - PacketSize: 64  Configurations: 1
 - Vendor: 0x0bda  Product 0x5411 Version 1.4
   Configuration: 1
   - Interfaces: 1 Self Powered Remote Wakeup 0mA
     Interface: 0
     - Alternate Setting 0, Endpoints: 1
     - Class Hub
     - Endpoint 1 In Interrupt MaxPacket 1 Interval 12ms
     - Endpoint 1 In Interrupt MaxPacket 1 Interval 12ms

3: Mass Storage,  USB Revision 2.0
 - TOSHIBA  TransMemory      BF988B2B1082CCA06C1E0C8B
 - Class: (from Interface) Mass Storage
 - PacketSize: 64  Configurations: 1
 - Vendor: 0x0930  Product 0x6544 Version 1.0
   Configuration: 1
   - Interfaces: 1 Bus Powered 200mA
     Interface: 0
     - Alternate Setting 0, Endpoints: 2
     - Class Mass Storage, Transp. SCSI, Bulk only
     - Endpoint 1 In Bulk MaxPacket 512
     - Endpoint 2 Out Bulk MaxPacket 512

4: Hub,  USB Revision 3.0
 - Generic 4-Port USB 3.0 Hub 
 - Class: Hub
 - PacketSize: 9  Configurations: 1
 - Vendor: 0x0bda  Product 0x0411 Version 1.4
   Configuration: 1
   - Interfaces: 1 Self Powered Remote Wakeup 0mA
   - String: "USB3.0 Hub"
     Interface: 0
     - Alternate Setting 0, Endpoints: 1
     - Class Hub
     - String: "Interrupt In Interface"
     - Endpoint 1 In Interrupt MaxPacket 2 Interval 8ms

5: Mass Storage,  USB Revision 3.0
 - ASMedia AS2115 00000000000000000000
 - Class: (from Interface) Mass Storage
 - PacketSize: 9  Configurations: 1
 - Vendor: 0x174c  Product 0x1153 Version 0.1
   Configuration: 1
   - Interfaces: 1 Self Powered 0mA
     Interface: 0
     - Alternate Setting 0, Endpoints: 2
     - Class Mass Storage, Transp. SCSI, Bulk only
     - Endpoint 1 In Bulk MaxPacket 1024
     - Endpoint 2 Out Bulk MaxPacket 1024


USB device 0: Vendor: TOSHIBA  Rev: 1.00 Prod: TransMemory     
            Type: Removable Hard Disk
            Capacity: 7400.0 MB = 7.2 GB (15155200 x 512)
reading rescue.nand.dtb
Filesize: 25762 bytes
25762 bytes
Size: 25762, got: 25762

25762 bytes read
Loading "rescue.nand.dtb" to 0x01FF2000 is OK.

reading nand.uImage
Filesize: 4661744 bytes
4661744 bytes
Size: 4661744, got: 4661744

4661744 bytes read
Loading "nand.uImage" to 0x03000000 is OK.

reading rescue.root.nand.cpio.gz_pad.img
Filesize: 2010515 bytes
2010515 bytes
Size: 2010515, got: 2010515

2010515 bytes read
Loading "rescue.root.nand.cpio.gz_pad.img" to 0x02200000 is OK.

reading bluecore.audio

** Unable to read "bluecore.audio" from usb 0:1 **
Loading "bluecore.audio" from USB failed.
## Booting kernel from Legacy Image at 03000000 ...
   Image Name:   Linux-3.10.24-rtk-nas-custom
   Image Type:   ARM Linux Kernel Image (uncompressed)
   Data Size:    4661680 Bytes = 4.4 MiB
   Load Address: 00108000
   Entry Point:  00108000
   Verifying Checksum ... OK
## Flattened Device Tree blob at 01ff2000
   Booting using the fdt blob at 0x01ff2000
   Loading Kernel Image ... OK
OK
Starting kernel ... 
[    1.110746] [drivers/i2c/busses/i2c-phoenix-priv.c] venus_i2c_bus_jam_recover  1416 end
[    1.120284] [drivers/i2c/busses/i2c-phoenix-priv.c] venus_i2c_bus_jam_recover  1416 end
[    1.130251] [drivers/i2c/busses/i2c-phoenix-priv.c] venus_i2c_bus_jam_recover  1416 end
[    1.479888] Initramfs unpacking failed: junk in compressed archive
[    1.497258] [WARNING]rtk119x_ir_probe Parsing DTB fail, Use default reg-ir-dpir = 60 .
[    1.507842] [arch/arm/mach-rtk119x/driver/irda/venus_ir.c] get reg-ir-dpir = 60ld us from dtb, regval=0x1620000lx 
[    1.650166] mtd: partition size too small (0)
[    1.677265] dwc3 18020000.dwc3: no usb2 phy configured
[    1.783863] cpufreq: Failed to obtain VDDARM: -517
[    1.788766] cpufreq: Only frequency scaling available
[    1.809842] cpufreq: Failed to obtain VDDARM: -517
[    1.814928] cpufreq: Only frequency scaling available
[    1.833830] mmc0: Hardware doesn't specify base clock frequency.
[    2.236733] drivers/rtc/hctosys.c: unable to open rtc device (rtc0)
Press ENTER button to force shell
[    2.433246] hub 3-0:1.0: port 1, status 0101, change 0000, 12 Mb/s
[    2.552973] usb 3-1: new high-speed USB device number 2 using xhci-hcd
[    2.619673] hub 4-0:1.0: port 1, status 0203, change 0000, 5.0 Gb/s
[    2.742992] usb 4-1: new SuperSpeed USB device number 2 using xhci-hcd
[    2.812772] hub 3-1:1.0: port 3, status 0101, change 0000, 12 Mb/s
[    2.912633] usb 3-1.3: new high-speed USB device number 3 using xhci-hcd
[    2.983106] hub 4-1:1.0: port 2, status 0203, change 0040, 5.0 Gb/s
[    3.313385] usb 4-1.2: new SuperSpeed USB device number 3 using xhci-hcd
Press FUNCTION button to force shell
custom initrd, looking for rootfs
ROOTFS: 3b8c3edc-3449-4425-8d41-16c2d03cfc43 -> /dev/sda2
BOOTFS: 1A08-FD3D -> /dev/sda1
OpenRC init version 0.52.1 starting
Starting sysinit runlevel

   OpenRC 0.52.1 is starting up Buildroot -g13eb565-dirty (armv7l)

 * Mounting /proc ...
 [ ok ]
 * Mounting /run ...

```

```
Realtek> env set bootcmd "bootr u"
Realtek> env save
Saving Environment to FACTORY...
[ENV] Writing to Factory... 
[FAC] factory_save: NAND
[rtk_write_ecc_page] entry... 
[rtk_write_ecc_page] entry... 
[rtk_write_ecc_page] entry... 
[rtk_write_ecc_page] entry... 
[rtk_write_ecc_page] entry... 

[FAC] Save to nand  OK
done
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