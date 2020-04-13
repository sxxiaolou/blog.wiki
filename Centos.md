## centos6.5
### [设置静态ip](http://www.cnblogs.com/xiluhua/p/6159508.html)   
### [iptables](https://www.awaimai.com/1650.html)

## centos7.2
1. vi /etc/sysconfig/network-scripts/ifcfg-ens33 配置网络静态ip
1. systemctl restart network 重启网络
1. systemctl stop firewalls 关闭防火墙
1. yum install iptables-services 安装ipatables
1. systemctl start iptables 开启iptables
1. netstat -ntlp 列出所有端口