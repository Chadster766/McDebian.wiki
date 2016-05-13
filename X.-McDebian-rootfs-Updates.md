#Rootfs Updates must be applied in sequential order.

***


## rootfs V1.0.0

### Fixes:

1. Dibbler V1.0.1 recompiled with --enable-resolvconf enabling resolvconf support so dibber-client no longer clobbers /etc/resolv.conf upon receiving an IPv6 DNS server from the ISP.

### Additions:

1. An hourly cron job to clear all memory caches to maximize available memory.

### Updates:

1. Wireless driver code update to 10.3.0.16 (Code Exceptions; see commit comments) Supporting DFS channels and some bug fixes.
1. Wireless Regulatory Domain database updates for the latest country code wireless specifications.

### Update instructions:

1) Login SSH into your router.

2) Change to the root directory.

`cd /`

3) Download the rootfs update.

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v1_0_0.gz
```

If you see the below error run command `apt-get install --reinstall libicu52`

```
wget: error while loading shared libraries: /usr/lib/arm-linux-gnueabihf/libicudata.so.52: Unable to run arch-specific checks
```

4) Apply update to rootfs.

`tar zxf mcdebian-rootfs-update-v1_0_0.gz`

5) **Recommended:** Disable AC protocol on the 2.4Ghz wireless (AFAIK AC protocol was never specified for 2.4Ghz frequency)

**WRT1900AC V1:**

`sed -i s/ieee80211ac=1/ieee80211ac=0/g /etc/hostapd/wlan0.conf`

**WRT1900AC V2 and WRT1200AC:**

`sed -i s/ieee80211ac=1/ieee80211ac=0/g /etc/hostapd/wlan1.conf`

6) Correct the bad implementation of the hourly cron job to free up memory caches.

```
rm /etc/cron.hourly/mcdebian
mv /usr/sbin/free_mem_caches /etc/cron.hourly
```

7) Reboot the router.

`reboot`

***
## rootfs V1.0.1

### Fixes:

1. Correctly implements the hourly cron job to free up memory caches.
2. Wireless driver code to solve the ampdu error appearing in journal. This could solve the delayed wireless performance issue.

### Additions:

 1. Francis Pereira's systemd\udev service and rule scripts have been added to standardize Ethernet and Wireless interface names so documentation can be constant across WRT1900\1200AC router models. This has the added benefit of keeping the eth0, eth1, wlan0 and wlan1 interfaces from being renamed after interface configuration changes.

### Update instructions:

1) Login SSH into your router.

2) Change to the root directory.

`cd /`

3) Download the rootfs update.

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v1_0_1.gz
```

4) **If the router is a WRT1900AC V1 that was initially setup by reversing the eth0, eth1, wlan0 and wlan1 interfaces change them back before applying the rootfs update:**

```
mv /etc/hostapd/wlan0.conf /etc/hostapd/wlan0.conf.bak
mv /etc/hostapd/wlan1.conf /etc/hostapd/wlan0.conf
mv /etc/hostapd/wlan0.conf.bak /etc/hostapd/wlan1.conf

sed -i s/wlan1/wlan0/ /etc/hostapd/wlan0.conf
sed -i s/wlan0/wlan1/ /etc/hostapd/wlan1.conf

sed -i s/eth1/eth1.bak/g /etc/network/interfaces
sed -i s/eth0/eth1/g /etc/network/interfaces
sed -i s/eth1.bak/eth0/g /etc/network/interfaces

sed -i s/eth0/eth1/g /etc/iptables.up.rules
sed -i s/eth0/eth1/g /etc/ip6tables.up.rules

sed -i s/eth0/eth1/g /etc/dibbler/client.conf
sed -i s/eth0/eth1/g /etc/dibbler/mcdebian-set-mac

sed -i s/eth0/eth1/g /etc/sysctl.conf
```

5) Apply update to rootfs.

`tar zxf mcdebian-rootfs-update-v1_0_1.gz`

6) Clear the current udev interface naming rules before you reboot.

`rm /etc/udev/rules.d/70-persistent-net.rules`

7) Reboot the router. 

`reboot`

***
## rootfs V1.1.0

### Fixes:

1. Wireless driver is upgraded to Version 10.3.0.17-20160324 and firmware of 88W8864 to version 7.2.9.2

### Additions:

### Update instructions:

1) Login SSH into your router.

2) Change to the root directory.

`cd /`

3) Download the rootfs update.

```
wget --user=mcdebian --password=mcdebian123 http://www.protechs-online.com/downloads/McDebian/rootfs-updates/mcdebian-rootfs-update-v1_1_0.gz
```

4) Apply update to rootfs.

`tar zxf mcdebian-rootfs-update-v1_1_0.gz`

5) Reboot the router. 

`reboot`