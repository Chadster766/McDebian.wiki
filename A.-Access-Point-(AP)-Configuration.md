##Configure Router as an Access Point (AP)

This configuration will make all the Ethernet ports and wireless interfaces on the AP into a single network switch. Using the base configuration the AP will use DHCP to get an IP Address from your main router. Any devices connected to the AP are in essence directly connected to the upstream network.

## AP Configuration

###If you are configuring a WRT1900AC V1 you must substitute eth0 with eth1 in the below commands

1) Disable the DHCP Server:

`systemctl disable isc-dhcp-server`

2) Disable IPv4 NAT and IPv4\IPv6 Firewall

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