# Network Troubleshooting

***

## WAN disconnecting upon DHCP IP Address renewal.

## **_Journal Example:_**

```
Oct 10 18:23:13 MCDEBIAN dhclient[2758]: DHCPREQUEST on eth0 to 10.168.xxx.xxx port 67
Oct 10 18:23:19 MCDEBIAN dhclient[2758]: DHCPREQUEST on eth0 to 10.168.xxx.xxx port 67
Oct 10 18:23:28 MCDEBIAN dhclient[2758]: DHCPREQUEST on eth0 to 10.168.xxx.xxx port 67
Oct 10 18:23:39 MCDEBIAN dhclient[2758]: DHCPREQUEST on eth0 to 10.168.xxx.xxx port 67
Oct 10 18:24:00 MCDEBIAN dhclient[2758]: DHCPREQUEST on eth0 to 10.168.xxx.xxx port 67
Oct 10 18:24:13 MCDEBIAN dhclient[2758]: DHCPREQUEST on eth0 to 10.168.xxx.xxx port 67
Oct 10 18:24:27 MCDEBIAN dhclient[2758]: DHCPREQUEST on eth0 to 10.168.xxx.xxx port 67
Oct 10 18:24:34 MCDEBIAN dhclient[2758]: DHCPREQUEST on eth0 to 10.168.xxx.xxx port 67
Oct 10 18:24:41 MCDEBIAN dhclient[2758]: DHCPREQUEST on eth0 to 255.255.255.255 port 67
Oct 10 18:24:41 MCDEBIAN dhclient[2758]: DHCPACK from 208.72.xxx.xxx
Oct 10 18:24:41 MCDEBIAN dhclient[2758]: bound to 172.19.xxx.xxx-- renewal in 91 seconds.
```

In the journal log example the repeated unicast DHCPREQUEST on eth0 are failures and IP communication will be down during that minute.

Notice the multicast DHCPREQUEST "DHCPREQUEST on eth0 to 255.255.255.255 port 67" succeeds immediately.

IMO this means the ISP DHCP Server is configure to not except unicast DHCP Requests.

## **_Solution:_**

Configure the router's dhcp client to only send multicast DHCP requests:

`vim /etc/dhcp/dhclient.conf`

Add this entry to the bottom of the file:

`supersede dhcp-server-identifier 255.255.255.255;`

`reboot`

### After this configuration change, monitoring the journalctl you should see only DHCP Request to the multicast 255.255.255.255 address.

***