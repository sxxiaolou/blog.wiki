## [mysql](http://www.runoob.com/mysql/mysql-tutorial.html)
## [解决远程连接mysql很慢的方法(mysql_connect 打开连接慢)](http://www.jb51.net/article/27616.htm)

1. 你想root使用123456从任何主机连接到mysql服务器  
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '123456' WITH GRANT OPTION;
2. 如果你想允许用户jack从ip为10.10.50.127的主机连接到mysql服务器，并使用654321作为密码  
mysql>GRANT ALL PRIVILEGES ON *.* TO 'jack'@’10.10.50.127’ IDENTIFIED BY '654321' WITH GRANT OPTION;  
mysql>FLUSH RIVILEGES  