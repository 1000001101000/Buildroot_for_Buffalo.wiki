

```
usb start
fatload usb 0:1 $kernel_loadaddr uimage-generic.buffalo
fatload usb 0:1 $fdt_loadaddr rtd-119x-nas-rescue.dtb
fatload usb 0:1 $rootfs_loadaddr uInitrd-generic.buffalo
bootm $kernel_loadaddr $rootfs_loadaddr $fdt_loadaddr
```