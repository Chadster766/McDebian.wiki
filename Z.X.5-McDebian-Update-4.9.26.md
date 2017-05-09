# Update 4.9.26

### Fixes:

1. WRT3200ACM wireless is now stable with the new mwlwifi driver architecture.
1. WRT3200ACM wireless LED indicator lights are working properly with the mwlwifi driver.

### Additions:
1. wpa-supplicant_2.6.0-1_armhf.deb

### Updates:
1. Linux kernel 4.9.26 updates
1. MWLWIFI driver version to 10.3.4.0-20170421
1. hostapd version 2.6
1. wpa-supplicant version 2.6

***

## Installation instructions for **_WRT1900AC, WRT1900ACS and WRT1200AC_** from a live McDebian router. 

1) Download McDebian 4.9.26 firmware and rootfs update.

`cd /`

### WRT1900AC V1 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1900AC-V1-FW_VER1_kernel_4.9.26.img
```

### WRT1900AC V2 and WRT1900ACS V1\V2 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1900AC-V2-FW_VER1_kernel_4.9.26.img
```

### WRT1200AC V1\V2 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1200AC-V1-FW_VER1_kernel_4.9.26.img
```

### McDebian Root File System Update:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v4.9.26-VER1.gz
tar zxf mcdebian-rootfs-update-v4.9.26-VER1.gz
```

2) Erase and write the McDebian 4.9.26 firmware to both primary and secondary image locations in nand flash.

```
flash_erase /dev/mtd4 0 0
flash_erase /dev/mtd6 0 0
nandwrite -p /dev/mtd4 McDebian-WRTxx00ACx-Vx-FW_VER1_kernel_4.9.26.img
nandwrite -p /dev/mtd6 McDebian-WRTxx00ACx-Vx-FW_VE13_kernel_4.9.26.img
```

3) Remove older McDebian kernel version modules.

`rm -rf /lib/modules/4.9.12`

4) Download and install wpa-supplicant_2.6.0-1_armhf.deb.

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/packages/wpa-supplicant_2.6.0-1_armhf.deb
dpkg -i supplicant_2.6.0-1_armhf.deb
```

5) Reboot router.

`reboot`

## Installation instructions for **_WRT3200ACM V1_** from a live McDebian router. 

1) Download McDebian 4.9.26 firmware and rootfs update.

`cd /`

### WRT3200ACM V1 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT3200ACM-V1-FW_VER1_kernel_4.9.26.img
```

### McDebian Root File System Update:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v4_9_26-VER1.gz
tar zxf mcdebian-rootfs-update-v4_9_26-VER1.gz
```

2) Erase and write the McDebian Kernel 4.9.26 firmware to both primary and secondary image locations in nand flash.

```
flash_erase /dev/mtd5 0 0
flash_erase /dev/mtd7 0 0
nandwrite -p /dev/mtd5 McDebian-WRT3200ACM-V1-FW_VER1_kernel_4.9.26.img
nandwrite -p /dev/mtd7 McDebian-WRT3200ACM-V1-FW_VER1_kernel_4.9.26.img
```

3) Remove older McDebian kernel version modules.

`rm -rf /lib/modules/4.9.12`

4) Download and install wpa-supplicant_2.6.0-1_armhf.deb.

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/packages/wpa-supplicant_2.6.0-1_armhf.deb.tar.gz
tar zxf ./wpa-supplicant_2.6.0-1_armhf.deb.tar.gz
dpkg -i supplicant_2.6.0-1_armhf.deb
```

5) Reboot router.

`reboot`
