# Update 4.8.15-VER3

### Fixes:
1. Hostapd would fail to start with new mwlwifi driver in McDebian 4.7.5\4.8.15 on routers that don't get the power table update from the dts file. This was due to the country code "EU" being hardcoded in mwlwifi and it not being a valid entry in the CRDA database. I've added "EU" to the CRDA database to resolve this issue.

### Additions:

New Kernel Modules and Firmware:

```
CONFIG_USB_SERIAL
CONFIG_USB_SERIAL_GENERIC
CONFIG_USB_SERIAL_OPTION
CONFIG_USB_NET_RNDIS_HOST
CONFIG_USB_NET_CDCETHER
CONFIG_USB_USBNET
CONFIG_BONDING
MWIFIEX
MWIFIEX_SDIO
```

### Updates:

1. WRT3200ACM V1 support for the third radio MWIFIEX which is interface mlan0. You will need to add this to /etc/network/interfaces, /etc/default/hostapd and create /etc/hostapd/mlan0.conf file to put this radio into operation.
1. Updated /etc/systemd/udev-network-interface-rules to work with WRT3200ACM's additional wireless interface.

***

## Installation instructions for **_WRT1900AC, WRT1900ACS and WRT1200AC_** from a live McDebian router. 

1) Download Kernel 4.8.15-VER3 McDebian firmware and it's corresponding rootfs modules.

`cd /`

### WRT1900AC V1 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1900AC-V1-FW_VER3_kernel_4_8_15.img
```

### WRT1900AC V2 and WRT1900ACS V1\V2 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1900AC-V2-FW_VER3_kernel_4_8_15.img
```

### WRT1200AC V1\V2 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT1200AC-V1-FW_VER3_kernel_4_8_15.img
```

### McDebian Root File System Update:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v4_8_15-VER3.gz
tar zxf mcdebian-rootfs-update-v4_8_15-VER3.gz
```

2) Erase and write the McDebian Kernel 4.8.15-VER3 firmware to both primary and secondary image locations in nand flash.

```
flash_erase /dev/mtd4 0 0
flash_erase /dev/mtd6 0 0
nandwrite -p /dev/mtd4 McDebian-WRTxx00ACx-Vx-FW_VER3_kernel_4_8_15.img
nandwrite -p /dev/mtd6 McDebian-WRTxx00ACx-Vx-FW_VER3_kernel_4_8_15.img
```

## Installation instructions for **_WRT3200ACM V1_** from a live McDebian router. 

1) Download Kernel 4.8.15-VER3 McDebian firmware and it's corresponding rootfs modules.

`cd /`

###WRT3200AC V1 Firmware:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/firmwares/McDebian-WRT3200AC-V1-FW_VER3_kernel_4_8_15.img
```

###McDebian Root File System Update:

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v4_8_15-VER3.gz
tar zxf mcdebian-rootfs-update-v4_8_15-VER3.gz
```

2) Erase and write the McDebian Kernel 4.8.15-VER3 firmware to both primary and secondary image locations in nand flash.

```
flash_erase /dev/mtd5 0 0
flash_erase /dev/mtd7 0 0
nandwrite -p /dev/mtd5 McDebian-WRT3200ACM-V1-FW_VER3_kernel_4_8_15.img
nandwrite -p /dev/mtd7 McDebian-WRT3200ACM-V1-FW_VER3_kernel_4_8_15.img
```
