# _**Under Construction**_

***


## U‐Boot Recovery Introduction
Recovering u-boot on the newer Linksys WRTxxxx\WRTxx series of routers entails using a Linux program and a USB to TTL connection to the router. 

U-Boot recovery is a last resort and should only be done if there is a good chance you corrupted u-boot by removing or overwriting mtd0, mtd1 or mtd2 nand partitions. 

## WRT U-Boot recovery process

### Required software:

1. [Tera Term](https://en.osdn.jp/projects/ttssh2/releases/)
1. [TFTP Server](http://tftpd32.jounin.net/tftpd32_download.html)
1. Linux x64 PC or VM (Example: Debian, Ubuntu, etc...)

### Download the version of u-boot for your WRT hardware version, kwboot and kwboot-patched

1. http://www.protechs-online.com/downloads/McDebian/u-boot-recovery/
1. [kwboot](http://www.protechs-online.com/downloads/McDebian/u-boot-recovery/x64/kwboot)
1. http://www.protechs-online.com/downloads/McDebian/u-boot-recovery/x64/kwboot-patched


1) Disable the DHCP server.

`systemctl disable isc-dhcp-server`

2) Disable IPv4 NAT and IPv4\IPv6 firewall.

```
iptables -D POSTROUTING -t nat -o eth0 -j MASQUERADE
iptables -D INPUT -i eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -D INPUT -i eth0 -p icmp -j ACCEPT

iptables-save > /etc/iptables.up.rules

ip6tables -D INPUT -i eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT
ip6tables -D INPUT -i eth0 -p ipv6-icmp -j ACCEPT
ip6tables -D INPUT -i eth0 -p udp -m state --state NEW -m udp --dport 546 -j ACCEPT

ip6tables-save > /etc/ip6tables.up.rules
```

3) Add Internet port to the bridge. 

```
sed -i "s/iface br0 inet static/iface br0 inet dhcp/" /etc/network/interfaces
sed -i "s/iface eth0 inet dhcp/iface eth0 inet manual/" /etc/network/interfaces
sed -i "s/bridge_ports eth1 wlan1 wlan0/bridge_ports eth0 eth1 wlan1 wlan0/" /etc/network/interfaces
```

4) Reboot

`reboot`

showdown.extension('targetlink', function() {
   return [{
      type: 'html',
      regex: /(<a [^>]+?)(>.*<\/a>)/g,
      replace: '$1 target="_blank"$2'
   }];
});