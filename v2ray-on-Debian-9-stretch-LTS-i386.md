#### install nginx

`vi /etc/apt/sources.list`

````
deb http://deb.debian.org/debian/ stretch main contrib non-free
deb-src http://deb.debian.org/debian/ stretch main contrib non-free

deb http://security.debian.org/ stretch/updates main contrib non-free
deb-src http://security.debian.org/ stretch/updates main contrib non-free
````

`apt update && apt upgrade && apt dist-upgrade`

`apt install nginx certbot python-certbot-nginx`

`certbot --nginx`




#### BBR
`echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf`

`echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf`

`lsmod | grep bbr`



#### download v2ray 
i386:
`wget https://github.com/v2ray/v2ray-core/releases/download/v4.21.0/v2ray-linux-32.zip`

amd64:
`wget https://github.com/v2ray/v2ray-core/releases/download/v4.21.0/v2ray-linux-64.zip`

##### under windows openssh
###### upload v2ray, need mkdir on server and chmod +x
`scp -P #port v2ray root@dun.com:/usr/bin/v2ray/v2ray`
`scp -P #port v2ctl root@dun.com:/usr/bin/v2ray`

`scp -P #port v2ray.service root@dun.com:/etc/systemd/system`
###### login server `vmkdir /etc/v2ray && vi /etc/v2ray/config.json`
`chmod +x /usr/bin/v2ray/v2ray`

`chmod +x /usr/bin/v2ray/v2ctl`
````
{
  "inbound":{
    "port":60001,
    "protocol":"vmess",
    "settings":{"clients":[{"id":"dc#c357#-6#d3-454#-####-a69515100b3f","alterId":64}]},
    "streamSettings":{"network":"ws"}
  },
  "outbound":{"protocol":"freedom"}
}
````

