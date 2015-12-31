## Backup Root File System

Once you have Debian running just the way you like it. It's a good idea to backup your root file system in case of USB drive failure.

## Backup the USB drive

Plug the USB drive into your computer, mount it and create a gzip compressed file of it:

```
mount /dev/sdb1 /mnt/usbkey
cd /mnt/usbkey
tar zcf /root/McDebian/McDebian-rootfs-baselines/mcdebian-router-WRT-1900-1200-base.gz ./*
umount /mnt/usbkey
```

It's a good time to check the files system on the USB drive for errors and have them auto fixed:

`fsck.ext4 /dev/sdb1`
