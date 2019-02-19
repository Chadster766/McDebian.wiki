## Configure Router as an Access Point (AP)

This configuration will make all the Ethernet ports and wireless interfaces on the AP into a single network switch. Using the base configuration the AP will use DHCP to get an IP Address from your main router. Any devices connected to the AP are in essence directly connected to the upstream network.

## AP Configuration

```
auto wan
#iface wan inet dhcp
iface wan inet manual
        #pre-up iptables-restore < /etc/iptables.up.rules
        pre-up ifup --ignore-errors br0

iface wan inet6 auto
        #pre-up ip6tables-restore < /etc/ip6tables.up.rules

iface br0 inet static
        bridge_ports lan1 lan2 lan3 lan4 wan
        address 192.168.200.11
        netmask 255.255.255.0
        network 192.168.200.0
        broadcast 192.168.200.255
        gateway 192.168.200.1
        pre-up /etc/network/mcdebian-model-check
```
AND
```
systemctl disable isc-dhcp-server
```

Keep in mind that for each WRT acting as an AP on the network will have to have unique local mac addresses specified in `/etc/network/mcdebian-model-check`.