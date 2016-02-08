## Network Troubleshooting

### DNS is not resolving on the router

The below command will list the DHCP Servers the router received via DHCP from the ISP:

`cat /etc/resolv.conf`

If this doesn't list the DNS Servers you are expecting you can reconfigure Debian's Dynamic DNS service:

```
rm /etc/resolv.conf
dpkg-reconfigure resolvconf
reboot
```

### Network issues after a McDebian clone, an interface MAC Address change or interfaces added

I've seen where the interfaces can get renamed by udev after a McDebian clone, a interface MAC Address change or interfaces added. To confirm that this issue is occurring the below command will list an interface as renamed.

`journalctl | grep renamed` 

**Exception: The WRT1900AC V1 with rootfs update V1.0.1 will display the below:**

```
root@MCDEBIAN:~# journalctl |grep renamed
Dec 31 18:00:17 MCDEBIAN kernel: mvneta f1070000.ethernet rename2: renamed from eth0
Dec 31 18:00:17 MCDEBIAN kernel: mvneta f1074000.ethernet eth0: renamed from eth1
Dec 31 18:00:17 MCDEBIAN systemd-udevd[2166]: renamed network interface eth0 to rename2
Dec 31 18:00:17 MCDEBIAN systemd-udevd[2158]: renamed network interface eth1 to eth0
Dec 31 18:00:17 MCDEBIAN kernel: mvneta f1070000.ethernet eth1: renamed from rename2
Dec 31 18:00:17 MCDEBIAN systemd-udevd[2166]: renamed network interface eth0 to eth1
Dec 31 18:00:19 MCDEBIAN kernel: mwlwifi 0000:02:00.0 rename4: renamed from wlan0
Dec 31 18:00:19 MCDEBIAN kernel: mwlwifi 0000:03:00.0 wlan0: renamed from wlan1
Dec 31 18:00:19 MCDEBIAN systemd-udevd[2159]: renamed network interface wlan0 to rename4
Dec 31 18:00:19 MCDEBIAN systemd-udevd[2161]: renamed network interface wlan1 to wlan0
Dec 31 18:00:19 MCDEBIAN kernel: mwlwifi 0000:02:00.0 wlan1: renamed from rename4
Dec 31 18:00:19 MCDEBIAN systemd-udevd[2159]: renamed network interface wlan0 to wlan1
```

The solution is simple. Force udev to use the original interface names by clearing the naming rules generate file with the below command. 

```
rm /etc/udev/rules.d/70-persistent-net.rules
touch /etc/udev/rules.d/70-persistent-net.rules
```

We are looking into better ways to manage the rules generator and how udev names devices.
