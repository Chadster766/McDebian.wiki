## Debian Thermal Protection

The Linksys WRT1900\1200 routers have temperature sensors built in. You can use those sensors to shutdown your router if one of it's components gets too hot. The configuration in this Wiki will use a cron job to check the thermal sensors every 30 seconds and shutdown the router if any of the sensors report 85deg C or higher. If a thermal shutdown occurs it will be logged in a file "/root/overheat.log".

## Add Thermal Protection

1) Install lm-sensors package that is used to read the sensors.

`apt-get install lm-sensors`

2) Auto detect the sensors by answering yes to all configuration questions.

`sensors-detect`

Check if auto detecting sensors was successful.

`sensors`

Output should be:

```
root@MCDEBIAN:~# sensors
tmp421-i2c-0-4c
Adapter: mv64xxx_i2c adapter
temp1:        +40.4 C
temp2:        +42.7 C

armada_thermal-virtual-0
Adapter: Virtual device
temp1:        +67.5 C
```

4) Create sensor configuration file for sensor labels.

```
cat <<'EOF' >> /etc/sensors3.conf
chip "tmp421-*"
        label temp1 "DDR"
        label temp2 "WIFI"
chip "armada_thermal-virtual-*"
        label temp1 "CPU"
EOF
```

Check that the sensor labels are correct:

`sensors`

Output should be:

```
root@MCDEBIAN:~# sensors
tmp421-i2c-0-4c
Adapter: mv64xxx_i2c adapter
DDR:          +40.4 C
WIFI:         +42.7 C

armada_thermal-virtual-0
Adapter: Virtual device
CPU:          +68.0 C
```

5) Make an executable script to check the sensors and do the shutdown when 85deg C is detected.

```
cat <<'EOF' >> /usr/sbin/thermal
#!/bin/sh
for TEMP in `sensors|cut -s -d+ -f2|cut -d. -f1`; do
        if [ $TEMP -ge 85 ]; then
                DATE=`date`;
                echo "$DATE: Overheat shutting down system" >> /root/overheat.log
                echo `sensors|grep +` >> /root/overheat.log
                systemctl poweroff;
		break;
        fi
done
sleep 30
for TEMP in `sensors|cut -s -d+ -f2|cut -d. -f1`; do
        if [ $TEMP -ge 85 ]; then
                DATE=`date`;
                echo "$DATE: Overheat shutting down system" >> /root/overheat.log
                echo `sensors|grep +` >> /root/overheat.log
                systemctl poweroff;
		break;
        fi
done
EOF
```
`chmod +x /usr/sbin/thermal`

6) Add the once a minute system cron job.

```
echo "* * * * * root /usr/sbin/thermal" >> /etc/cron.d/mcdebian
chmod 644 /etc/cron.d/mcdebian
```

7) Change cron default logging to only log errors otherwise the journal would be flooded with cron entries.

`sed -i "s/#EXTRA_OPTS=\"\"/EXTRA_OPTS=\'-L 4\'/" /etc/default/cron`

8) Reboot

`reboot`