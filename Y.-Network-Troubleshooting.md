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

The solution is simple. Force udev to use the original interface names by clearing the naming rules generate file with the below command. 

`rm /etc/udev/rules.d/70-persistent-net.rules`

We are looking into better ways to manage the rules generator and how udev names devices.
