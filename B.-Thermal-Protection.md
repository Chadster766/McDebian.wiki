## Debian Thermal Protection

The Linksys WRT1900\1200 routers have temperature sensors built in. You can use those sensors to shutdown your router if one of it's components gets too hot or turn on the cooling fan if the router has one. If a thermal protection action occurs it will be logged in a file "/root/overheat.log".

Thanks to @ValCher (Linksys Forum User) for providing the WRT1900AC V1 fan control gpio information and base control script.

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

##WRT1900AC V1 Fancontrol

1) Create Fancontrol service.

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

2) Create Fancontrol script.

```
cat <<'EOF' >> /usr/local/sbin/fancontrol
#!/bin/sh

START=80        #Temperature in Celsius to start fan
STOP=75         #Temperature in Celsius to stop fan

echo 1 > /sys/class/hwmon/hwmon0/pwm1_enable

sleep 5

while true ; do

        K=`cat /sys/class/hwmon/hwmon0/pwm1`

        for TEMP in `cut -c 1-2 /sys/class/hwmon/hwmon2/temp1_input`; do
                if [ $TEMP -ge $START ]; then
                        if [ $K -eq 0 ]; then
                                DATE=`date`;
                                echo "$DATE: On Fan" >> /root/overheat.log
                                echo `sensors|grep +` >> /root/overheat.log
                                echo 255 > /sys/class/hwmon/hwmon0/pwm1;
                                break;
                        fi
                fi
        done

        for TEMP in `cut -c 1-2 /sys/class/hwmon/hwmon2/temp1_input`; do
                if [ $TEMP -le $STOP ]; then
                        if [ $K -eq 255 ]; then
                                DATE=`date`;
                                echo "$DATE: Off Fan" >> /root/overheat.log
                                echo `sensors|grep +` >> /root/overheat.log
                                echo 0 > /sys/class/hwmon/hwmon0/pwm1;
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

3) Reboot

`reboot`

##WRT1900AC V2, WRT1900ACS V1 and WRT1200AC v1 Overheat Shutdown 

1) Add a systemd service for overheat protection

```
cat <<'EOF' >> /etc/systemd/system/thermalcontrol.service
[Unit]
Description=WRT1900AC V2, WRT1900ACS V1 and WRT1200AC Thermal Control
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

2) Create the on overheat shutdown script.
```
cat <<'EOF' >> /usr/local/sbin/thermalcontrol
#!/bin/sh
while true ; do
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
done
EOF
```

`chmod +x /usr/local/sbin/thermalcontrol`

`systemctl enable thermalcontrol.service`

3) Reboot

`reboot`