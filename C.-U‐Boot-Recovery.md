# _**Under Construction**_

***


## U‐Boot Recovery Introduction
Recovering u-boot on the newer Linksys WRTxxxx\WRTxx series of routers entails using a Linux program and a USB to TTL connection to the router. 

U-Boot recovery is a last resort and should only be done if there is a good chance you corrupted u-boot by removing or overwriting mtd0, mtd1 or mtd2 nand partitions. 

## WRT U-Boot recovery process

### Required software:

1. [Tera Term](https://en.osdn.jp/projects/ttssh2/releases/)
1. [TFTP Server](http://tftpd32.jounin.net/tftpd32_download.html)

**(Only if you can't access u-boot)**

3. Linux x64 PC or VM (Example: Debian, Ubuntu, etc...)

### Download the version of u-boot for your WRT hardware version, kwboot and kwboot-patched

1. http://www.protechs-online.com/downloads/McDebian/u-boot-recovery/
1. http://www.protechs-online.com/downloads/McDebian/u-boot-recovery/x64/kwboot
1. http://www.protechs-online.com/downloads/McDebian/u-boot-recovery/x64/kwboot-patched

### If you still have access to u-boot on the WRT follow these instructions:

1) Get to the WRT u-boot prompt

2) Start your TFTP Server

3) Run command to load u-boot image to mtd0 partition
```
setenv serverip 192.168.1.2
tftp 2000000 WRTxxxx_uboot_1.0.0.bin
nand erase 0 200000
nand write 2000000 0 200000
reset
```
### If u-boot isn't operational you will need to boot the WRT with kwboot or kwboot-patched in order to load the u-boot image to mtd0 partition

1) On the Linux PC load u-boot image into WRT memory via USB to TLL cable. Turn the WRT on at the same time you press enter to run the kwboot command. The timing is hard so you may have to attempt this multiple times before it loads.

```
./kwboot -t /dev/ttyUSB0 -b ../../WRT_series_BootCode_2/WRT_series_BootCode/WRT3200ACM_uboot_1.0.0.bin -B 115200 -p

#OR

./kwboot-patched -f -t -p -b ../../WRT_series_BootCode_2/WRT_series_BootCode/WRT3200ACM_uboot_1.0.0.bin -B 115200 /dev/ttyUSB0
```

2) Wait for kwboot to load which take a while. Be careful not to press a key to get the u-boot prompt once u-boot start otherwise you will have to do it over again. Keep in mind the point of this step it to get a u-boot prompt.

3) Get to the WRT u-boot prompt

4) Start your TFTP Server

5) Run command to load u-boot image to mtd0 partition
```
setenv serverip 192.168.1.2
tftp 2000000 WRTxxxx_uboot_1.0.0.bin
nand erase 0 200000
nand write 2000000 0 200000
reset
```
