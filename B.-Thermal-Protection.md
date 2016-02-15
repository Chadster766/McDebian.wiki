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

5) Add a systemd service for thermal or fan control.

**WRT1900AC V2 and WRT1900AC**

```
cat <<'EOF' >> /etc/systemd/system/thermalcontrol.service
[Unit]
Description=WRT1900AC V2 and WRT1200AC Thermal Control
After=networking.service

[Service]
Type=simple
ExecStart=/usr/local/sbin/thermalcontrol
ExecStop=/usr/bin/pkill thermalcontrol
PrivateTmp=true
NonBlocking=yes

[Install]
WantedBy=multi-user.target
EOF
```

**WRT1900AC V1 Only:**

```
cat <<'EOF' >> /etc/systemd/system/fancontrol.service
[Unit]
Description=WRT1900AC V1 Fan Control
After=networking.service

[Service]
Type=simple
ExecStart=/usr/local/sbin/fancontrol
ExecStop=/usr/bin/pkill fancontrol
PrivateTmp=true
NonBlocking=yes

[Install]
WantedBy=multi-user.target
EOF
```
5) Make an executable service script to check the sensors and preform thermal protection actions.

**WRT1900AC V2 and WRT1900AC**

```
cat <<'EOF' >> /usr/local/sbin/thermalcontrol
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

`chmod +x /usr/local/sbin/thermalcontrol`

`systemctl enable thermalcontrol.service`

**WRT1900AC V1 Only:**

```
cat <<'EOF' >> /usr/local/sbin/fancontrol
#!/bin/sh

START=80        #start fan
STOP=75         #stop fan

echo 24 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio24/direction

sleep 5

while true ; do

        K=`cat /sys/class/gpio/gpio24/value`

        for TEMP in `cut -c 1-2 /sys/class/thermal/thermal_zone0/temp`; do
                if [ $TEMP -ge $START ]; then
                        if [ $K -eq 0 ]; then
                                DATE=`date`;
                                echo "$DATE: On Fan" >> /root/overheat.log
                                echo `sensors|grep +` >> /root/overheat.log
                                echo 1 > /sys/class/gpio/gpio24/value;
                                break;
                        fi
                fi
        done

        for TEMP in `cut -c 1-2 /sys/class/thermal/thermal_zone0/temp`; do
        if [ $TEMP -le $STOP ]; then
                if [ $K -eq 1 ]; then
                        DATE=`date`;
                        echo "$DATE: Off Fan" >> /root/overheat.log
                        echo `sensors|grep +` >> /root/overheat.log
                        echo 0 > /sys/class/gpio/gpio24/value;
                        break;
                fi
        fi
        done
        sleep 5
done
EOF
```
`chmod +x /usr/local/sbin/fancontrol`

`systemctl enable fancontrol.service`

8) Reboot

`reboot`