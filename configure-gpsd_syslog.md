[gpsd_syslog.py](https://github.com/asmodianx/433_wi_pi/blob/master/scripts/python/gpsd_syslog.py)

pico /etc/systemd/system/gpsd_syslog.service

        `[Unit]`
        `Description=Python GPSD Syslog`
        `After=gpsd.service multi-user.target`
        `[Service]`
        `SuccessExitStatus=0 1`
        `ExecStart=/usr/local/bin/gpsd_syslogd.py`
        `[Install]`
        `WantedBy=multi-user.target`

pico /etc/rsyslog.d/00-433wipi.conf

        `:syslogtag, contains, "rtl_433"`
        `@127.0.0.1:2514`
        `:syslogtag, contains, "seckc_wi_pi"`
        `@127.0.0.1:2514`


