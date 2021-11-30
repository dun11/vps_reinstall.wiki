Download the script on your VPS and execute it with root privileges

WARNING The script will delete any data in your VPS!

wget http://tinyurl.com/vps2arch

chmod +x vps2arch

./vps2arch

Some Debian VPS images don't have the CA certificates installed, so wget will give you the following errors:

ERROR: The certificate of `gitlab.com' is not trusted.

ERROR: The certificate of `gitlab.com' hasn't got a known issuer.

To fix them just execute apt-get install ca-certificates and then re-execute the previous commands.