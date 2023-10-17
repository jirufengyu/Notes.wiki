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