## 网络文件挂载

https://zhuanlan.zhihu.com/p/141714106

## 密钥登陆
本地生成密钥

ssh-keygen生成私钥和公钥

将公钥放到服务器中

`cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`

## tar分卷打包压缩解压

1、tar 分卷打包压缩

`tar -zcf - ROOT | split -b 10m - ROOT.tar.gz ` 

（按10MB分割，也可以写1G等等自定义大小）
最后要提醒但是那两个"-"不要漏了，那是tar的ouput和split的input的参数。

把ROOT文件夹打包压缩成ROOT.tar.gz00，ROOT.tar.gz01，ROOT.tar.gz02……文件

2、使用tar分卷解压

首先cat命令将分卷包合拼,再解压

`cat ROOT.tar.gz* > ROOT.tar.gz`

`tar -zxf ROOT.tar.gz`

## 端口转发

`ssh -L 4333:localhost:8000 root@xxxxx -N -f`

本地调用4333端口，就可以获得服务器8000端口上的结果

## 环境
所有的pip都显示同样的列表，发现是在~/路径下有个~/bin和~/pip的变量，猜想是别人把conda环境装在用户路径下了，在~/.bashrc中找不到相应的命令，但是把~/.bash_profile
删了就好了

## 离线下载软件包并递归下载所有依赖
https://blog.csdn.net/zgp210317/article/details/120586189

先安装apt-rdepends

sudo apt install apt-rdepends

此命令将下载vim及所有依赖

apt download $(apt-rdepends vim | grep -v "^ ")

如果遇到错误

E: Can't select candidate version from package debconf-2.0 as it has no candidate

可以使用以下命令

apt-get download $(apt-rdepends vim | grep -v "^ " | sed 's/debconf-2.0/debconf/g')

## 下载工具
aria2

https://ivo-wang.github.io/2019/04/18/%E5%85%B3%E4%BA%8Earia2%E6%9C%80%E5%AE%8C%E6%95%B4%E7%9A%84%E4%B8%80%E7%AF%87/

最简单命令

`1、Download from WEB`
`# aria2c -c -s 5 http://example.org/mylinux.iso`
`-c : 断点续传`
`-s : 使用线程数`

## git使用
https://blog.csdn.net/m0_45234510/article/details/120181503