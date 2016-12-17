<!-- TOC -->

- [Install Kernel 4.9](#install-kernel-49)
    - [Ubuntu](#ubuntu)
        - [Debian Official](#debian-official)
- [Grub](#grub)
    - [Ubuntu / Debian](#ubuntu--debian)
- [Enable [TCP BBR](./Links#tcp-bbr-congestion-based-congestion-control) of Kernel 4.9](#enable-tcp-bbrlinkstcp-bbr-congestion-based-congestion-control-of-kernel-49)
    - [Manually Load and check BBR module(Optional)](#manually-load-and-check-bbr-moduleoptional)
    - [Enable tcp_congestion_control temporarily](#enable-tcp_congestion_control-temporarily)
    - [Enable tcp_congestion_control permanently](#enable-tcp_congestion_control-permanently)
    - [Check](#check)
- [Docker](#docker)
    - [Install(kernel>=3.10)](#installkernel310)
- [Ethernet](#ethernet)
- [Proxy](#proxy)
- [Firewall](#firewall)
    - [CentOS](#centos)
    - [All](#all)
    - [Ubuntu 16](#ubuntu-16)
- [Nginx](#nginx)
    - [Display file as text](#display-file-as-text)
- [Storage](#storage)
- [VSphere / ESXi](#vsphere--esxi)
    - [[Raw disk mapping (RDM)](https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=1026256)](#raw-disk-mapping-rdmhttpskbvmwarecomselfservicemicrositessearchdolanguageen_uscmddisplaykcexternalid1026256)
    - [[Config](https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2042141)](#confighttpskbvmwarecomselfservicemicrositessearchdolanguageen_uscmddisplaykcexternalid2042141)
        - [Backup](#backup)
        - [Restore](#restore)
    - [vmdk](#vmdk)

<!-- /TOC -->


# Install Kernel 4.9
## Ubuntu
```
mkdir kernel-4.9 && cd kernel-4.9

wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.9/linux-headers-4.9.0-040900_4.9.0-040900.201612111631_all.deb
wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.9/linux-headers-4.9.0-040900-generic_4.9.0-040900.201612111631_amd64.deb
wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.9/linux-image-4.9.0-040900-generic_4.9.0-040900.201612111631_amd64.deb

sudo dpkg -i *.deb
```
Tested on Debian 8.6 and Ubuntu 16.10.
### Debian Official
```
echo  "deb http://ftp.de.debian.org/debian experimental main"  >>  /etc/apt/sources.list
apt-get update && apt-cache search linux-image-4.9
```

# Grub
## Ubuntu / Debian
```
awk -F\' '/menuentry / {print $2}' /boot/grub/grub.cfg
vi /etc/default/grub
update-grub
reboot
```

# Enable [TCP BBR](./Links#tcp-bbr-congestion-based-congestion-control) of Kernel 4.9
## Manually Load and check BBR module(Optional)
```
modprobe tcp_bbr
lsmod | grep bbr
sysctl net.ipv4.tcp_available_congestion_control
```
## Enable tcp_congestion_control temporarily
`sysctl -w net.ipv4.tcp_congestion_control=bbr`
## Enable tcp_congestion_control permanently
```
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
```
## Check
```
sysctl net.ipv4 | grep control
tc qdisc show
```

# Docker
## Install(kernel>=3.10)
```
curl -fsSL https://get.docker.com/ | sh
sudo systemctl enable docker.service
sudo systemctl start docker
```

# Ethernet
```
ls -l /sys/class/net/
ip addr show dev eth1
ifconfig ens7 10.99.0.10/16 up
ip addr flush dev eth0
ifconfig eth0 0.0.0.0 0.0.0.0 && dhclient  
dhclient -r eth0
dhclient eth0
```

# Proxy
```
export http_proxy=http://192.168.4.10:7778/  
export https_proxy=$http_proxy   
export no_proxy="localhost,127.0.0.1,192.168.*.*,10.*.*.*,172.16.*.*"  
export ftp_proxy=$http_proxy  
export rsync_proxy=$http_proxy
```

# Firewall
## CentOS
```
firewall-cmd --permanent --zone=public \
--add-rich-rule="rule family="ipv4" \
source address="1.2.3.4/32" \
port protocol="tcp" port="4567" accept"

firewall-cmd --zone=public --add-port=4433/tcp --permanent
firewall-cmd --zone=public --add-port=4433/udp--permanent
firewall-cmd --reload
firewall-cmd --list-all

service firewalld stop 
```

## All
```
iptables -I INPUT -i docker0 -j ACCEPT
iptables -I INPUT -s  localhost -j ACCEPT

iptables -A INPUT --dport 5355 -j DROP
iptables -A INPUT -p tcp -m multiport  --dport 3306,6379 -j DROP
iptables -A INPUT -p udp --dport 161 -j ACCEPT
iptables-save
iptables -L --line-numbers
iptables -D INPUT 2
```
## Ubuntu 16
```
ufw allow 11200:11299/tcp
```

# Nginx
## Display file as text
```
location /code/ {
    # All files in it
    location ~* {
        add_header Content-Type text/plain;
    }
}
```

# Storage
```
parted -s /dev/vdb mklabel gpt
parted -s /dev/vdb unit mib mkpart primary 0% 100%
mkfs.ext4 /dev/vdb1

mkdir /mnt/blockstorage
echo >> /etc/fstab
echo /dev/vdb1               /mnt/blockstorage       ext4    defaults,noatime 0 0 >> /etc/fstab
mount /mnt/blockstorage
```

# VSphere / ESXi
## [Raw disk mapping (RDM)](https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=1026256)
```
ls -alh /vmfs/devices/disks
vmkfstools -r /vmfs/devices/disks/<device> example.vmdk
vmkfstools -z /vmfs/devices/disks/<device> example.vmdk
```

## [Config](https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2042141)
### Backup
`vim-cmd hostsvc/firmware/backup_config`
### Restore
```
vim-cmd hostsvc/maintenance_mode_enter
vim-cmd hostsvc/firmware/restore_config /tmp/configBundle.tgz
```
## vmdk
```
vmkfstools -i "source.vmdk" -d thin "destination.vmdk"
```
The tool also reverts a vmdk which was blown up, back into a thin file! ([Ref](http://www.how2blog.de/?p=98))