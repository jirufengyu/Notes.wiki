## 索引
`torch.nonzero(label==1)` 可以生成label中label等于1的索引
## 参数注册问题
[参数](https://blog.csdn.net/leelitian3/article/details/122702379)

## tensorboard
在服务器上运行，在本地查看https://zhuanlan.zhihu.com/p/403439895

`ssh -L 本地端口:127.0.0.1:TensorBoard端口 用户名@服务器的IP地址 -p 服务器登录端口`

本地端口：查看 tensorboard 结果时，在浏览器中输入地址时的端口号
TensorBoard端口：运行Tensorboard时指定的端口（默认为6006）
服务器登陆端口：登录服务器时指定的端口（默认为22）

`tensorboard --logdir ./tensorboard --port 6006`

## 提前编译
`python setup.py bdist_wheel`

提前编译的包wheel在dist/下

## Dataloader
Dataloader中的sampler当采用多卡的时候需要用distributedsampler， lightning torch中自动会把sampler变成distributedsampler。

Pin_memory=True通常没问题，如果爆Too many open files的错或者Pin memory thread exited unexpectedly。可以在文件中加上
```
import torch.multiprocessing

torch.multiprocessing.set_sharing_strategy('file_system')
```

## 清空缓存
torch.cuda.empty_cache()

## 混合精度训练
当混合精度训练的时候, 最好不要在forward里计算loss， 或者说在forward里所有的精度要保持一致，否则可能在backward的时候出现精度不一致的错误。可以参考open-x-embodiment里mlp head的loss在外面计算，diffusion head在里面计算，具体原因还不知道

## deepspeed和accelerate报错
报错"up NCCL communicator and retreiving ncclUniqueld from [0] via c10d key-value store"

可能是网卡问题，通过设置NCCL_SOCKET_IFNAME=eth0解决

## 训练中梯度爆炸

https://blog.csdn.net/weixin_44441131/article/details/106155293

## pycharm来debug torchrun
script那里选择torch/distributed/run.py，下面参数框里填其他
![image](https://github.com/user-attachments/assets/1f2920c9-239d-44e6-8366-a412c678821b)
