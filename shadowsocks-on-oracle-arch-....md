
手动开启BBR ：
#编辑sysctl.conf           
vi /etc/sysctl.conf
#在文件内加入
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
#关闭selinux
vi  /etc/sysconfig/selinux
#修改为
SELINUX=disabled
#重启服务器
reboot 
#查看BBR开启是否成功
lsmod | grep bbr