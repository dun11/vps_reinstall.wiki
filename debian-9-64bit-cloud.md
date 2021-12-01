`vi /etc/ssh/sshd_config`

Port 60022

`mv /etc/apt/sources.list /etc/apt/sources.list.master`

`vi /etc/apt/sources.list`

[https://wiki.debian.org/LTS/Using](https://wiki.debian.org/LTS/Using)

deb http://deb.debian.org/debian/ stretch main contrib non-free
deb-src http://deb.debian.org/debian/ stretch main contrib non-free

deb http://security.debian.org/ stretch/updates main contrib non-free
deb-src http://security.debian.org/ stretch/updates main contrib non-free

apt update

apt search linux-image | grep cloud-amd64

apt install linux-image-4.19-cloud-amd64


apt update

apt install linux-image-cloud-amd64

查看内核：

uname -r

uname -a

查看机器中存在的所有内核：

dpkg --get-selections | grep linux-


下面就是删除多余的内核了,比如上面的4.15.0-106内核

apt remove 内核版本号
#比如下面的4.15.0-106版内核
apt remove linux-headers-4.15.0-106 linux-headers-4.15.0-106-generic linux-image-4.15.0-106-generic linux-modules-4.15.0-106-generic linux-modules-extra-4.15.0-106-generic
删除之后我们再来查看一下内核：

dpkg --get-selections | grep linux-


会看到刚刚卸载掉的内核状态变成了deinstall，那么就需要用下面命令清理一下这些残留。

dpkg -P 版本号
#还是以上面的4.15.0-106版内核为例
dpkg -P linux-image-4.15.0-106-generic linux-modules-4.15.0-106-generic linux-modules-extra-4.15.0-106-generic
执行后，旧内核也就清理干净了。当然刚刚下载的deb包也可以删除掉，这个就不多说了。


开启BBR
自Linux内核4.9版以后已经是默认自带了bbr，所以升级内核后就不需要另外安装bbr。只需要配置一下sysctl文件即可。

添加bbr配置：

echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf

echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf

重载sysctl:

sysctl -p

检查bbr运行状态：

lsmod | grep bbr

出现bbr字样，也就说明开启成功了。

