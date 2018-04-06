log gps:

crontab -e

add:
        */2 * * * * cat /tmp/gps.txt|logger

