## centos6.5
### 设置静态ip
1. vim /etc/sysconfig/network-scripts/ifcfg-eth0  
DEVICE=eth0                               #描述网卡对应的设备别名  
BOOTPROTO=static                          `#设置网卡获得 ip 的方式，选项：static【静态指定】、dhcp【协议】、bootp【协议】`  
HWADDR=00:0c:29:24:e2:1b  
IPV6INIT=no  
NM_CONTROLLED=no  
ONBOOT=yes  
TYPE=Ethernet  
UUID="e6ecacb0-4608-47f9-b56c-49c5d2f61e2a"  
IPADDR=192.168.178.131                    #设置自己喜欢的ip地址,保持在同一个网段  
NETMASK=255.255.255.0　　　　　　　　　　　 #网卡对应的网络掩码  
GATEWAY=192.168.178.2　　　　　　　　　　　 #保持在同一网段  
DNS1=192.168.178.2 　　　　　　　　　　　　 #DNS1服务器的地址，保持在同一网段  
USERCTL=no  
2. vi /etc/sysconfig/network  

## centos7.2
