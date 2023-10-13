## 全局取消ssl认证

https://blog.csdn.net/qq_36608036/article/details/126339728

`
import ssl  \n
ssl._create_default_https_context = ssl._create_unverified_context
`

``