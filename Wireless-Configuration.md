1. ## ## Debian Access Point Configuration

McDebian uses hostapd service to create a Wireless Access Point (AP). Standard Router and AP firmwares do the same thing but are hardcoded for one purpose or the other. Debian give us the flexibility to configure it any why we like.

Wireless configuration files are located:

```
/etc/hostapd/wlan0.conf
/etc/hostapd/wlan1.conf
```

Don't ask me for all the possible configurations because I don't know them :smile: 

## McDebian Wireless Base Configuration

### 2.4Ghz:

1. Protocol: b\g\n
1. SSID: McDebian24
1. Wireless Security: WPA2 Personal
1. Wireless Password: mcdebian123
1. WMM Support: enabled
1. Wireless Channel: 5
1. Wireless Channel Widths: 20Mhz and 40Mhz


### 5Ghz:

1. Protocol: n\ac
1. SSID: McDebian50
1. Wireless Security: WPA2 Personal
1. Wireless Password: mcdebian123
1. WMM Support: enabled
1. Wireless Channel: 36
1. Wireless Channel Widths: 20Mhz, 40Mhz and 80Mhz
