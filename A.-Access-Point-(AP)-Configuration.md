## Configure Router as an Access Point (AP)

This configuration will make all the Ethernet ports and wireless interfaces on the AP into a single network switch. Using the base configuration the AP will use DHCP to get an IP Address from your main router. Any devices connected to the AP are in essence directly connected to the upstream network.

## AP Configuration in /etc/network/interfaces

```
# interfaces(5) file used by ifup(8) and ifdown(8)
# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

auto lo
iface lo inet loopback

auto eth0
iface eth0 inet manual

auto eth1
iface eth1 inet manual

auto lan1
iface lan1 inet manual

auto lan2
iface lan2 inet manual

auto lan3
iface lan3 inet manual

auto lan4
iface lan4 inet manual

iface wlp1s0 inet manual
	
iface wlp2s0 inet manual

auto wan
#iface wan inet dhcp
iface wan inet manual
        #pre-up iptables-restore < /etc/iptables.up.rules
        pre-up ifup --ignore-errors br0

iface wan inet6 auto
        #pre-up ip6tables-restore < /etc/ip6tables.up.rules

#iface br0 inet static
iface br0 inet dhcp
        bridge_ports lan1 lan2 lan3 lan4 wan
        pre-up /etc/network/mcdebian-model-check
```
AND
```
systemctl disable isc-dhcp-server
```

Keep in mind that for each WRT acting as an AP on the network will have to have unique local mac addresses specified in `/etc/network/mcdebian-model-check`.