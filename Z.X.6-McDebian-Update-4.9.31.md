# Update 4.9.31

### Fixes:

1. WRT3200ACM MVNETA Buffer Manager change in DTS to have the short buffers not shared

### Additions:

### Updates:
1. Linux kernel 4.9.31 updates
1. MWLWIFI driver version to 10.3.4.0-20170606

***

## Installation instructions for **_WRT1900AC, WRT1900ACS and WRT1200AC_** from a live McDebian router. 

1) Download McDebian 4.9.31 firmware and rootfs update.

`cd /`

### WRT1900AC V1 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1900AC-V1-FW_VER1_kernel_4.9.31.img
```

### WRT1900AC V2 and WRT1900ACS V1\V2 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1900AC-V2-FW_VER1_kernel_4.9.31.img
```

### WRT1200AC V1\V2 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1200AC-V1-FW_VER1_kernel_4.9.31.img
```

### McDebian Root File System Update:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v4.9.31-VER1.gz
tar zxf mcdebian-rootfs-update-v4.9.31-VER1.gz
```

2) Erase and write the McDebian 4.9.31 firmware to both primary and secondary image locations in nand flash.

```
flash_erase /dev/mtd4 0 0
flash_erase /dev/mtd6 0 0
nandwrite -p /dev/mtd4 McDebian-WRTxx00ACx-Vx-FW_VER1_kernel_4.9.31.img
nandwrite -p /dev/mtd6 McDebian-WRTxx00ACx-Vx-FW_VE13_kernel_4.9.31.img
```

3) Remove older McDebian kernel version modules.

`rm -rf /lib/modules/4.9.12` or `rm -rf /lib/modules/4.9.26`

4) Download and install wpa-supplicant_2.6.0-1_armhf.deb.

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/packages/wpa-supplicant_2.6.0-1_armhf.deb
dpkg -i wpa-supplicant_2.6.0-1_armhf.deb
```

5) If you skipped McDebian update 4.9.26 then download and install hostapd 2.6.

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/packages/McDebian-hostapd-2.6.tar.gz
tar zxf McDebian-hostapd-2.6.tar.gz
```

6) Reboot router.

`reboot`

## Installation instructions for **_WRT3200ACM V1_** from a live McDebian router. 

1) Download McDebian 4.9.31 firmware and rootfs update.

`cd /`

### WRT3200ACM V1 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT3200ACM-V1-FW_VER1_kernel_4.9.31.img
```

### McDebian Root File System Update:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v4.9.31-VER1.gz
tar zxf mcdebian-rootfs-update-v4.9.31-VER1.gz
```

2) Erase and write the McDebian Kernel 4.9.26 firmware to both primary and secondary image locations in nand flash.

```
flash_erase /dev/mtd5 0 0
flash_erase /dev/mtd7 0 0
nandwrite -p /dev/mtd5 McDebian-WRT3200ACM-V1-FW_VER1_kernel_4.9.31.img
nandwrite -p /dev/mtd7 McDebian-WRT3200ACM-V1-FW_VER1_kernel_4.9.31.img
```

3) Remove older McDebian kernel version modules.

`rm -rf /lib/modules/4.9.12` or `rm -rf /lib/modules/4.9.26`

4) Download and install wpa-supplicant_2.6.0-1_armhf.deb.

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/packages/wpa-supplicant_2.6.0-1_armhf.deb
dpkg -i wpa-supplicant_2.6.0-1_armhf.deb
```

5) If you skipped McDebian update 4.9.26 then download and install hostapd 2.6.

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/packages/McDebian-hostapd-2.6.tar.gz
tar zxf McDebian-hostapd-2.6.tar.gz
```

6) Reboot router.

`reboot`
