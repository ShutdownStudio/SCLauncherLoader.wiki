### 前言
本软件会下载该配置文件以动态调整各项步骤的运行方式，如果您需要使用请参考本文进行修改。

 :watermelon: 请务必仔细阅读并填写配置文件
 :coffee: 发布前请务必测试再发布
 :honey_pot: 填写完成后请查看wiki内关于setup.ini的文档


```
[Prepare]
PingList=mirrors.tuna.tsinghua.edu.cn|sm.myapp.com
[Net]
NetDownload=https://sm.myapp.com/original/Drivers/dotnetfx45_full_x86_x64.exe
[Java]
AllowVersion=8|11|16
VersionTips=Java8：相对稳定 || Java11：稳定 || Java16：推荐
DefaultVersion=11
[Launcher]
LauncherType=zip
LauncherDownload=https://gitee.com/shutdownstudio/sclauncher/attach_files/894298/download/Launcher.zip
[Program]
LowestVersion=101
ReleasesLink=https://gitee.com/shutdownstudio/sclauncher-loader/releases
BlackVersion=100
BlackMessage=safHuKOsdjEuMC4w08nT2rG7tvHS4teq1NijrM/W1Nq4w7Dmsb7S0bG7t+K9+6Gj1K2w5s/C1NjBtL3To7podHRwczovL2dpdGVlLmNvbS9zaHV0ZG93bl9jcmFmdC9zY2xhdW5jaGVyLWxvYWRlcqGjyOe5+8T6srvKx7TTIHh4yO28/tSwIM/C1Ni1xKOsx9LI7bz+xL/CvLD8uqwgc2V0dXAuaW5pIM7EvP6jrMT6v8nE3NDo0qrBqs+1xPrPwtTYsb7I7bz+tcTH/rXAtcTM4bmp1d+how==
```

### 正文
 **[Prepare]节点 - 步骤: 准备** 
1. PingList:只支持以“|”为分隔符。必须包含两个，否则程序会因为数组越界崩溃。检查使用PING命令，只PING一次，若失败会提示是否终止运行

 **[Net]节点 - 步骤: 补全环境** 
1. NetDownload：一般无须更改此项 || .Net下载链接(直链)

 **[Java]节点 - 步骤: 检察环境** 
1. AllowVersion：允许选择安装的Java版本。分隔符可以是任意内容，程序检查时仅会查找输入内容能否在此配置项中被找到
PS:主要是因为有些MOD不能使用太高的Java才制作的

 **[Launcher]节点 - 步骤: 准备启动器** 
1. LauncherType：最终下载到的启动器文件是否为.exe，填写非"exe"会使用7zip自动解压文件(仅支持7zip可解压的压缩格式)；exe会运行程序，exe程序使用CMD指令启动，用户需要手动进行解压。无论何种方式，请确保文件解压后所有文件在本程序 运行目录>SCLL>Temp>Launcher文件夹内，程序会自动复制Launcher文件夹下所有文件到程序运行目录
2. LauncherDownload: 启动器下载链接，必须为直链！！！不要填什么网盘链接，程序不会自动为你打开网盘页面，只会把网盘页面保存为html

 **[Program]节点 - 步骤: 初始化** 
1. LowestVersion：_非必要情况请不要修改此值。_ 只能为三位数字，用于限制能读取本配置的最低版本，这样您就可以放心修改本配置任何内容了。PS: 程序版本信息只能在源码的 常量表 内修改，通常为三位数字，比如v1.0.0则数字为100
2. BlackVersion：_非必要情况请不要修改此值。_ 只能为三位数字，格式与LowestVersion相同。填写后该版本的所有程序无法正常使用，用于阻止版本传播或者恶意转载(亲身经历——被某软件园转载)使用
3. BlackMessage：_非必要情况请不要修改此值。_ 如果当前程序已被封禁，提示的信息。需要使用GBK编码的Base64，UTF-8编码的经过程序解码显示会乱码

