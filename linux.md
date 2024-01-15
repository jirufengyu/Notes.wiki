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
