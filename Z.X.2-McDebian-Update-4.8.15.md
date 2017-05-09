# Update 4.8.15

### Fixes:

### Additions:

### Updates:
1. Linux 4.8.15 update
1. MWLWIFI driver version to 10.3.2.0-20161124
1. WRT3200ACM V1 support added

***

##Installation instructions for the **_WRT1900AC V1_** from a live McDebian router:

1) Download Kernel 4.8.15 McDebian firmware and it's corresponding rootfs modules.

```
cd /
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1900AC-V1-FW_VER1_kernel_4_8_15.img
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v4_8_15.gz
tar zxf mcdebian-rootfs-update-v4_8_15.gz
```

4) Erase and write the McDebian Kernel 4.8.15 firmware to both primary and secondary image locations in nand flash.

```
flash_erase /dev/mtd4 0 0
flash_erase /dev/mtd6 0 0
nandwrite -p /dev/mtd4 McDebian-WRT1900AC-V1-FW_VER1_kernel_4_8_15.img
nandwrite -p /dev/mtd6 McDebian-WRT1900AC-V1-FW_VER1_kernel_4_8_15.img
```

5) Remove older McDebian kernel version modules.

`rm -rf /lib/modules/4.7.5`

***

## Installation instructions for **_WRT1900AC V2, WRT1900ACS and WRT1200AC_** from a live McDebian router. 

1) Download Kernel 4.8.15 McDebian firmware and it's corresponding rootfs modules.

`cd /`

### WRT1900AC V2 and WRT1900ACS V1\V2 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1900AC-V2-FW_VER1_kernel_4_8_15.img
```

### WRT1200AC V1\V2 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1200AC-V1-FW_VER1_kernel_4_8_15.img
```

### McDebian Root File System Update:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v4_8_15.gz
tar zxf mcdebian-rootfs-update-v4_8_15.gz
```

2) Erase and write the McDebian Kernel 4.8.15 firmware to both primary and secondary image locations in nand flash.

```
flash_erase /dev/mtd4 0 0
flash_erase /dev/mtd6 0 0
nandwrite -p /dev/mtd4 McDebian-WRT1x00AC-Vx-FW_VER1_kernel_4_8_15.img
nandwrite -p /dev/mtd6 McDebian-WRT1x00AC-Vx-FW_VER1_kernel_4_8_15.img
```

3) Remove older McDebian kernel version modules.

`rm -rf /lib/modules/4.7.5`
