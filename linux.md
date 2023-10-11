## 网络文件挂载

https://zhuanlan.zhihu.com/p/141714106

## 密钥登陆
本地生成密钥

ssh-keygen生成私钥和公钥

将公钥放到服务器中

`cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`