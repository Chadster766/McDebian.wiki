# Update 4.9.12

### Fixes:

1. EU country code no longer required for mwlwifi in this driver version.

### Additions:

### Updates:
1. Linux 4.9.12 updates
1. MWLWIFI driver version to 10.3.2.0-20170110
1. Changes to udev-network-interface-rules to better handle the WRT3200ACM third dual band radio

***

## Installation instructions for **_WRT1900AC, WRT1900ACS and WRT1200AC_** from a live McDebian router. 

1) Download Kernel 4.9.12 McDebian firmware and it's corresponding rootfs modules.

`cd /`

### WRT1900AC V1 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1900AC-V1-FW_VER1_kernel_4.9.12.img
```

### WRT1900AC V2 and WRT1900ACS V1\V2 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1900AC-V2-FW_VER1_kernel_4.9.12.img
```

### WRT1200AC V1\V2 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1200AC-V1-FW_VER1_kernel_4.9.12.img
```

### McDebian Root File System Update:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v4.9.12-VER1.gz
tar zxf mcdebian-rootfs-update-v4.9.12-VER1.gz
```

2) Erase and write the McDebian Kernel 4.9.12 firmware to both primary and secondary image locations in nand flash.

```
flash_erase /dev/mtd4 0 0
flash_erase /dev/mtd6 0 0
nandwrite -p /dev/mtd4 McDebian-WRTxx00ACx-Vx-FW_VER1_kernel_4.9.12.img
nandwrite -p /dev/mtd6 McDebian-WRTxx00ACx-Vx-FW_VE13_kernel_4.9.12.img
```

3) Remove older McDebian kernel version modules.

`rm -rf /lib/modules/4.8.15`

## Installation instructions for **_WRT3200ACM V1_** from a live McDebian router. 

1) Download Kernel 4.9.12 McDebian firmware and it's corresponding rootfs modules.

`cd /`

### WRT3200AC V1 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT3200AC-V1-FW_VER1_kernel_4.9.12.img
```

### McDebian Root File System Update:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v4.9.12-VER1.gz
tar zxf mcdebian-rootfs-update-v4.9.12-VER1.gz
```

2) Erase and write the McDebian Kernel 4.9.12 firmware to both primary and secondary image locations in nand flash.

```
flash_erase /dev/mtd5 0 0
flash_erase /dev/mtd7 0 0
nandwrite -p /dev/mtd5 McDebian-WRT3200ACM-V1-FW_VER1_kernel_4.9.12.img
nandwrite -p /dev/mtd7 McDebian-WRT3200ACM-V1-FW_VER1_kernel_4.9.12.img
```

3) Remove older McDebian kernel version modules.

`rm -rf /lib/modules/4.8.15`