今早发现 Let’s Encrypt 证书过期了，可是明明记得自己之前是配置了自动续期的啊。经过一番排查发现，原来之前使用的 certbot 官网推荐的 autorenew 方式，证书是刷新了，但是由于 nginx 没有重启，所以新证书没有生效。那准备改为使用 Systemd 来自动给证书续期。

先来添加一个 service:

`vi /etc/systemd/system/letsencrypt.service`

`vi /etc/systemd/system/certbot.service`
```
[Unit]
Description=Weekly certbot renewal

[Service]
Type=oneshot
ExecStart=/usr/bin/certbot renew --quiet --agree-tos
ExecStartPost=/bin/systemctl reload nginx.service
```

````
[Unit]
Description=Let's Encrypt renewal

[Service]
Type=oneshot
ExecStart=/usr/bin/certbot renew --quiet --agree-tos
ExecStartPost=/bin/systemctl reload _nginx.service_

trojan.service
````

然后添加一个 systemd timer 来定时触发这个服务：

`vi /etc/systemd/system/letsencrypt.timer`


````
[Unit]
Description=Daily renewal of Let's Encrypt's certificates

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
````
`vi /etc/systemd/system/certbot.timer`

````
[Unit]
Description=Weekly certbot renewal

[Timer]
OnCalendar=weekly
Persistent=true

[Install]
WantedBy=timers.target
````

启动服务，开启 timer：

`systemctl enable letsencrypt.timer`

`systemctl start letsencrypt.timer`


`systemctl enable certbot.timer`

`systemctl start letsencrypt.timer`

可以通过命令 systemctl list-timers 来查看 systemd 所有的定时服务。