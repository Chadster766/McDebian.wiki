#Under construction :smile: 
## rootfs V1.0.0

### Fixes:

1. Dibbler V1.0.1 recompiled with --enable-resolvconf enabling resolvconf support so dibber-client no longer clobbers /etc/resolv.conf symbolic link upon receiving an IPv6 DNS server from the ISP.

### Additions:

1. An hourly cron job to clear all memory caches to maximize available memory.

### Updates:

1. Wireless driver code update to 10.3.0.16 (Code Exceptions; see commit comments) Supporting DFS channels and some bug fixes.
1. Wireless Regulatory Domain database updates for the latest country code wireless specifications.

### Update instructions:

