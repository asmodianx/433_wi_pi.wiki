save logfiles
pico /etc/fstab
add:
        /dev/sda1 /mnt vfat defaults,user,noauto 0 0

Add momentary button leads to pin's 9 and 11

pico /usr/local/bin/button.py

        #!/usr/bin/python
        import RPi.GPIO as GPIO
        GPIO.setmode(GPIO.BCM)
        GPIO.setup(17, GPIO.IN, pull_up_down=GPIO.PUD_UP)
        if GPIO.input(17):
                print "0"
        else:
                print "1"
        
        GPIO.cleanup()
        
pico /usr/local/bin/record_shutdown.sh

        #!/bin/bash
        BUTTON=`/usr/local/bin/button.py`
        if [ -f /tmp/shutdown ]; then
                echo "Already shutting down"
        else
                if [ $BUTTON = "1" ]; then
                        touch /tmp/shutdown
                        service kismet stop
                        service rtl_433 stop
                        service gpsd stop
                        killall rtl_433
                        killall kismet_server
                        mount /mnt
                        rm /mnt/*.tar
                        mount 
                        tar -cvf /mnt/logs.tar /var/log/.
                        sync
                        umount /mnt
                        sync
                        rm /tmp/shutdown
                        halt -p
                else
                        echo "Button is $BUTTON, Not shutting down"
                fi
        fi

pico /etc/rc.local

add:

     rm /tmp/shutdown
