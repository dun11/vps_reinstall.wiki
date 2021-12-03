Based on #Oracle VPS #Arch #Shadowsocks

##### Change VPS OS from Oracle to Arch (or Debian)
[Tested VPS Providers · Wiki · Timothy Redaelli / vps2arch · GitLab](https://gitlab.com/drizzt/vps2arch/-/wikis/Tested-VPS-Providers)

###### Tested VPS Providers
VPS Provider|Original Linux Distro|Status|Note
-|-|-|-
BandwagonHost|Debian 9 (x86_64)|Supported
Vultr|Ubuntu 17.04 (x86_64)|Not supported|Completely breaks VPS, can't access basic Linux commands
Oracle Cloud|Oracle Linux 8.0 (x86_64)|Supported

###### Download the script on your VPS and execute it with root privileges
    wget http://tinyurl.com/vps2arch
    chmod +x vps2arch
    ./vps2arch

###### Enable BBR

~~_为内核加载 bbr 模块_~~

~~_`echo "tcp_bbr" > /etc/modules-load.d/modules.conf`_~~

```
# 为内核加载 bbr 模块
echo "tcp_bbr" > /etc/modules-load.d/modules.conf

# 将默认的拥塞算法设置为 bbr
vi /etc/sysctl.d/bbr.conf
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr

# 重启服务器后验证一下
sysctl net.ipv4.tcp_congestion_control

#查看BBR开启是否成功
lsmod | grep bbr
```

###### install shadowsocks on arch
`pacman -S shadowsocks-libev`

###### Edit the DEFAULT configuration on arch
`vi /etc/shadowsocks-libev/config.json`
```
{
  "server":["::0","0.0.0.0"],
  "server_port":8388,
  "encryption_method":"chacha20-ietf-poly1305",
  "password":"ciphercode",
  "mode":"tcp_and_udp",
  "fast_open":false
}
```

###### Start the service

```
# Start the service
vi /usr/lib/systemd/system/shadowsocks-libev-server@.service
# config file to "/etc/shadowsocks-libev/config.json"

systemctl enable shadowsocks-libev-server@..service
systemctl status shadowsocks-libev-server@..service
```

###### clash config.json
```
proxies:
  - {name: PROXY,type: ss,server: aaa.com,port: 8388,cipher: chacha20-ietf-poly1305,password: "ciphercode",udp: true}
```

