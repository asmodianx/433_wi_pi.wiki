compile:
        git clone https://github.com/merbanan/rtl_433.git
        cd rtl_433
        mkdir build
        cd build
        cmake ..
        make all
        make install

create script:
pico /usr/local/bin/rtl_433.sh
        #!/bin/bash
        /usr/local/bin/rtl_433 -F json -G|logger -t rtl_433

create service:
pico /etc/systemd/system/rtl_433.service

        [Unit]
        Description=rtl_433
        After=network.target auditd.service

        [Service]
        SuccessExitStatus=0 1
        ExecStart=/usr/local/bin/rtl_433.sh
        Restart=always
        RestartSec=3
        [Install]
        WantedBy=multi-user.targetmake install

