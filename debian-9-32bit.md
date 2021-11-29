`vi /etc/ssh/sshd_config`

Port 60022

`mv /etc/apt/sources.list /etc/apt/sources.list.master`

`vi /etc/apt/sources.list`

[https://wiki.debian.org/LTS/Using](https://wiki.debian.org/LTS/Using)

deb http://deb.debian.org/debian/ stretch main contrib non-free
deb-src http://deb.debian.org/debian/ stretch main contrib non-free

deb http://security.debian.org/ stretch/updates main contrib non-free
deb-src http://security.debian.org/ stretch/updates main contrib non-free



