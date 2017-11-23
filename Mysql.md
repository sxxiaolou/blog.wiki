## [mysql](http://www.runoob.com/mysql/mysql-tutorial.html)
## [解决远程连接mysql很慢的方法(mysql_connect 打开连接慢)](http://www.jb51.net/article/27616.htm)

1. 你想root使用123456从任何主机连接到mysql服务器  
mysql>grant all privileges  on *.* to root@'%' identified by "root";   
mysql>flush privileges;  