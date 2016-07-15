# Shadowsocks

## Auto install Shadowsocks Server:

https://github.com/teddysun/shadowsocks_install  
https://github.com/iMeiji/shadowsocks_install

### shadowsocks-libev install at Debian or CentOS:

https://teddysun.com/357.html  
https://gist.github.com/aa65535/ea090063496b0d3a1748

# LightSword
https://github.com/UnsignedInt8/LightSword

curl --silent --location https://rpm.nodesource.com/setup_4.x | bash -  
yum install -y nodejs

npm install lightsword -g

Server: lsserver -f  
Client: lslocal -s server_addr -f  
Relay:  lsbridge -s server_addr -f  


# Optimize

https://github.com/iMeiji/shadowsocks_install/wiki/shadowsocks-optimize



## 速锐

查看锐速当前状态: /serverspeeder/bin/serverSpeeder.sh stats  
查看所有命令: /serverspeeder/bin/serverSpeeder.sh help

## Finalspeed

https://blog.kuoruan.com/82.html

service iptables start  
iptables -I INPUT -p tcp --dport ssh端口号 -j ACCEPT  
iptables -I OUTPUT -p tcp --sport ssh端口号 -j ACCEPT  
service iptables save

wget  https://soft.kuoruan.com/finalspeed/install_fs.sh  
chmod +x install_fs.sh  
./install_fs.sh 2>&1 | tee install.log

mkdir -p /fs/cnf/ ; echo 新端口号 > /fs/cnf/listen_port ; sh /fs/restart.sh

chmod +x /etc/rc.local  
echo sh /fs/start.sh >> /etc/rc.local

crontab -e  	
0 3 * * * sh /fs/restart.sh`


