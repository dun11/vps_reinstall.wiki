甲骨文Oracle Cloud 一键脚本： 允许SSH 使用 root 和 密码 登录

#!/bin/bash
echo root:######## | sudo chpasswd root
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/g' /etc/ssh/sshd_config;
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/g' /etc/ssh/sshd_config;
sudo service sshd restart