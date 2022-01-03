### install nginx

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

### download v2ray 

`wget https://github.com/v2ray/v2ray-core/releases/download/v4.21.0/v2ray-linux-32.zip`


