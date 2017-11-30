## lsof
yum install lsof –y  
[lsof 命令详解](https://www.cnblogs.com/ggjucheng/archive/2012/01/08/2316599.html)
## netstat -ntlp（查看端口号）
## [linux内存使用情况](https://pewae.com/2017/07/how-to-add-swap-on-centos-7.html)

## 分配swap缓存
dd if=/dev/zero of=/swapfile bs=1024 count=1024000  //分配1G  
mkswap /swapfile //制作swap文件  
swapon swapfile //让Swap文件生效  
swapon -s //查看当前SWAP  

## 编译命令
-c  
只是编译不链接，生成目标文件“.o”  

-S  
只是编译不汇编，生成汇编代码  

-E  
只进行预编译，不做其他处理  

-g  
在可执行程序中包含标准调试信息  

-o file  
把输出文件输出到file里  

-v  
打印出编译器内部编译各过程的命令行信息和编译器的版本  

-I dir
在头文件的搜索路径列表中添加dir目录

-L dir  
在库文件的搜索路径列表中添加dir目录  

-static  
链接静态库  

-llibrary  
连接名为library的库文件  

-Wall  
允许发出Gcc提供的所有有用的报警信息  

-Dmacro 定义指定的宏，使它能够通过源码中的#ifdef进行检验；(-D)  

-lpthread  
线程库  
-lm  
数学库  