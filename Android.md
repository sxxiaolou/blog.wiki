https://www.cnblogs.com/gis-flying/p/7146126.html

Android Studio 使用逍遥模拟器调试
（一）、找到你的逍遥安卓模拟器的安装目录运行服务。

1.开始--“运行”--输入“cmd”，进入逍遥安装模拟器的MEmu目录下，

例如：

我的逍遥安卓模拟器安装目录是：D:\Program Files\Microvirt\MEmu，

则输入命令：cd D:\Program Files\Microvirt\MEmu

2.输入：adb start-server

运行如下：

D:\Program Files\Microvirt\MEmu>adb start-server
* daemon not running. starting it now on port 5037 *
* daemon started successfully *

（二）、找到你AS的SDK安装目录，并运行adb连接。

例如：

我的AS的SDK安装目录是：D:\SDK

则运行如下：

D:\Program Files\Microvirt\MEmu>cd D:\SDK\AndroidSDK\platform-tools

D:\SDK\AndroidSDK\platform-tools>adb connect 127.0.0.1:21503
adb server is out of date.  killing...
* daemon started successfully *
connected to 127.0.0.1:21503

（三）启动AS、启动逍遥安卓模拟器，运行AS代码，则在弹出框中，就可以看到你运行的逍遥模拟器了。
简化的bat命令

@rem 在Android studio和逍遥模拟器都启动的情况下调试代码
@echo on
cd /d D:\\Android_sdk\\sdk\\platform-tools
adb start-server

cd /d D:\\Program Files\\Microvirt\\MEmu
adb connect 127.0.0.1:21503
pause