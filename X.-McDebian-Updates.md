#McDebian Updates must be applied in sequential order.

***


## Update 4.4.18

### Fixes:
1. Firmware download fix in drivers/mwlwifi/fwdl.c

https://github.com/kaloz/mwlwifi/commit/03046745b6695b1be935ee698e94e01a0be100f4?diff=unified

### Additions:

### Updates:
1. Kernel 4.4.17 update
1. Kernel 4.4.18 update

### Update instructions:

1) Login SSH into your router.

2) Change to the root directory.

`cd /`

3) Download the McDebian update.

```
This update is in beta at this time.
```
If you see the below error run command `apt-get install --reinstall libicu52`

```
wget: error while loading shared libraries: /usr/lib/arm-linux-gnueabihf/libicudata.so.52: Unable to run arch-specific checks
```

4) Apply update.

`This update is in beta at this time.`

5) Reboot the router. 

`reboot`