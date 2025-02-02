# Installation Procedure

## Specify Device
To select the target device run `make menuconfig` then input the name of the model's device-tree (without the file extension) into `kernel->In-tree Device Tree Source file names`
 
![image](https://github.com/user-attachments/assets/1d693aee-1781-4b02-8176-92a5ea5071b2)


## HDD Boot
Like with most Buffalo devices the bootloader scans the “Partition #1” on each drive looking for an ext3 filesystem with the appropriate boot files to load.

The build process generates `disk.img` which can be written directly to a sata disk via USB adapter etc as well as a `rootfs.ext3` and `boot.ext3` which can be written to a drive with appropriate partitions if you want to make manual partition adjustments. 

```
# dd if=output/images/disk.img of=/dev/sdx bs=4k
262144+0 records in
262144+0 records out
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 28.7101 s, 37.4 MB/s
```


## NAND Boot


