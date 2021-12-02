



# BBR

## 为内核加载 bbr 模块

`echo "tcp_bbr" > /etc/modules-load.d/modules.conf`


## 将默认的拥塞算法设置为 bbr

`echo "net.core.default_qdisc=fq" > /etc/sysctl.d/bbr.conf`

`echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.d/bbr.conf`

## 重启服务器后验证一下

`sysctl net.ipv4.tcp_congestion_control`




Turn on:

# echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
# echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
# sysctl -p
# sysctl net.ipv4.tcp_available_congestion_control
# sysctl net.ipv4.tcp_congestion_control
Enable It:

# echo "net.core.default_qdisc=fq" >> /etc/sysctl.d/tcp-bbr.conf
# echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.d/tcp-bbr.conf
Check:

 lsmod | grep bbr



甲骨文Oracle Cloud 一键脚本： 允许SSH 使用 root 和 密码 登录

`#!/bin/bash`
`echo root:######## | sudo chpasswd root`
`sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/g' /etc/ssh/sshd_config;`
`sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/g' /etc/ssh/sshd_config;`
`sudo service sshd restart`