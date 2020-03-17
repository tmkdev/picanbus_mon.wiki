[Set up your Pi. ](https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up)

Configure your Raspberry Pi for SSH. Set up locale and timezones via raspi-config. Set up networking as you need to. Change your password from the default.

Log in.

```
wget https://raw.githubusercontent.com/tmkdev/picanbus_mon/master/install.sh
bash install.sh 2>&1 | tee install.log
```
It will reboot into the app. 