pico /etc/kismet/kismet.conf

Add:
        ncsource=wlan0

        logprefix=/var/log/kismet

        syslogtype=all

Change:

        gps=false to gps=true

(kismet does not work with Raspi zero or 3 wifi)

optional for bluetooth add:
        ncsource=hci0

create service file:
pico /etc/systemd/system/kismet.service

        [Unit]
        Description=Kismet server
        After=gpsd.service multi-user.target

        [Service]
        SuccessExitStatus=0 1
        ExecStart=/usr/bin/kismet_server -s
        Restart=always
        RestartSec=5

        [Install]
         WantedBy=multi-user.target

edit network interfaces
pico /etc/network/interfaces

        auto wlan1

        iface wlan1 inet manual

        if-preup iwconfig wlan1 mode monitor

        auto wlan0

        iface wlan0 inet manual

        if-preup iwconfig wlan1 mode monitor