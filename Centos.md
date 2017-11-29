## centos6.5
### [设置静态ip](http://www.cnblogs.com/xiluhua/p/6159508.html)   
### [iptables](https://www.awaimai.com/1650.html)
### [lsof](http://www.linuxidc.com/Linux/2014-10/108512.htm)
## centos7.2
1. systemctl stop firewalls 关闭防火墙
2. yum install iptables-services 安装ipatables
3. systemctl start iptables 开启iptables
4. netstat -ntlp 列出所有端口