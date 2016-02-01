# 适用版本

0 -> 1

# 功能说明

## Systemd Service Configuration

有两个Systemd服务配置文件，一个是静态的服务文件（没有Install section），另一个是定时器。如下：

```
# FILE: /lib/systemd/system/sysupgrade_downloader.service

[Unit]
Description=Mininas Sysupgrade Downloader

[Service]
Type=simple
ExecStart=/usr/local/sbin/mininas_sysupgrade_download

# FILE: /lib/systemd/system/sysupgrade_downloader.timer
[Unit]
Description=Mininas Sysupgrade Downloader Timer

[Timer]
OnBootSec=3min
OnUnitActiveSec=4h

[Install]
WantedBy=timers.target
```
## Download script

```
FILE: /usr/local/sbin/mininas_sysupgrade_download
```

