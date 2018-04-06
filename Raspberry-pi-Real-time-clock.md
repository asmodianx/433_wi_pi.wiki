Real time clock
[Adafruit DS1307 RTC](https://www.adafruit.com/product/3296)

*(subject to time drift but moot because we have GPS disciplined time service running.
This is for initial boot so we dont get time skew)

install :

Wiring is simple:
1. Connect VCC on the breakout board to the 5.0V pin of the Pi (if using DS1307) 1. Connect VCC on the breakout board to the 3.3V pin of the Pi (if using PCF8523 or DS3231)
2. Connect GND on the breakout board to the GND pin of the Pi
3. Connect SDA on the breakout board to the SDA pin of the Pi
4. Connect SCL on the breakout board to the SCL pin of the Pi

sudo apt-get install python-smbus i2c-tools

run raspi-config
enable i2c
reboot

verify that device is connected
sudo i2cdetect -y 1
look for ID #68

ou can add support for the RTC by adding a device tree overlay. Run
sudo nano /boot/config.txt
to edit the pi configuration and add whichever matches your RTC chip:
dtoverlay=i2c-rtc,ds1307

sudo apt-get -y remove fake-hwclock
sudo update-rc.d -f fake-hwclock remove

Run sudo nano /lib/udev/hwclock-set and comment out these three lines:

   #if [ -e /run/systemd/system ] ; then 

   #exit 0

   #fi

check hw time
sudo hwclock -D -r

write hw time
sudo hwclock -w

