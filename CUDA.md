## CUDA兼容性（在低版本的CUDA driver上安装高版本CUDA runtime）
起因是我想装jax-0.4.20，但是该版本的jax只有CUDA-12.3，cudnn8.9的包。

使用nvidia-smi命令查看服务器上的Driver Version是470.57.02， 可兼容的最高CUDA Version是11.4

在查阅英伟达官网[CUDA兼容性](https://docs.nvidia.com/deploy/cuda-compatibility/index.html#manually-installing-from-runfile)后，发现470.57.02的驱动支持向后兼容，也就是说经过CUDA兼容性，可以安装CUDA-12.4的运行时环境。

### 原理
以往的驱动版本不支持CUDA兼容性，如下图，如果要在R418上的驱动上使用CUDA 11.0，我们需要同时将Driver R418升级到R450，讲CUDA 10.1升级到CUDA 11.0

![image](https://github.com/jirufengyu/Notes/assets/43691125/402ac918-7af6-449b-b7da-f060278ea671)

在驱动版本R470以后支持CUDA兼容性。如下图，我们只需要安装一个user-mode library和CUDA 11.0就可以了。当然图中的版本只是实例，并不是说R418的驱动就支持CUDA兼容性。

![image](https://github.com/jirufengyu/Notes/assets/43691125/0972a536-aa3a-49b7-93da-54365099b9af)

### 哪些CUDA及驱动版本适用
![image](https://github.com/jirufengyu/Notes/assets/43691125/53141e1c-ee7a-4a89-a74e-da61e69c6de2)

如上表所示， C表示兼容，X表示不兼容，Not required 表示不需要。
注意！！！如果你的驱动器版本是R525, R515, R510, R465, R460, R455, R450, R440, R418, R410, R396, R390这些，就不支持CUDA兼容性。一些具有新特性的版本比如R495也不支持CUDA兼容性

有两个例子来帮助我们读这个表：
1. CUDA-12.4运行时包与驱动器版本R470，R535兼容，对于550不需要，因为他自带12.4的CUDA运行时
2. 如果我要在470上安装CUDA-12-3运行时，只需要装12-3或者12-4的兼容包就可以了。

### 怎么装CUDA兼容包

#### 在线装兼容包
可以参考[官网讲解](https://docs.nvidia.com/deploy/cuda-compatibility/index.html)

#### 离线装兼容包
还是以在最高支持CUDA-11.4的470.57.02驱动器上装CUDA-12.3运行时为例。

我们先下载CUDA-12.3运行时，通常放到/usr/local/cuda-12.3里，这个教程有很多，我就不再赘述了。
创建/usr/local/cuda-12.3/compat文件夹以备接下来放兼容包。

兼容包实际上是新版本driver里的几个lib，包含下面四个类型的文件。

* libcuda.so.* - the CUDA Driver
* libnvidia-nvvm.so.* - JIT LTO ( CUDA 11.5 and later only)
* libnvidia-ptxjitcompiler.so.* - the JIT (just-in-time) compiler for PTX files
* libcudadebugger.so.* -GPU debugging support for CUDA Driver (CUDA 11.8 and later only)

所以第一步我们先下载新版本的驱动器，[驱动器地址](https://www.nvidia.com/Download/index.aspx?lang=en-us)。根据我的硬件类型V100，linux，以及需求填好表后，如下图。这里没有填CUDA-12.3，是因为该硬件配置没有CUDA-12.3的选项，所以我们填一个更高版本的CUDA-12.4也可以适配。

![image](https://github.com/jirufengyu/Notes/assets/43691125/a043c42f-c210-4ce7-961c-e421063042c3)

填好之后下载该驱动。我下载的文件是NVIDIA-Linux-x86_64-550.54.15.run。运行`sh NVIDIA-Linux-x86_64-550.54.15.run -x`来解压该包，进入文件夹，copy上面的四个文件到/usr/local/cuda-12.3/compat。对四个文件用`ln -s`命令创建软连接
结果如下面所示
![image](https://github.com/jirufengyu/Notes/assets/43691125/161f5a5a-fd52-4612-938a-4532b5dc3fa4)

最后需要引入环境变量`LD_LIBRARY_PATH=/usr/local/cuda/compat:$LD_LIBRARY_PATH`

### 检查是否安装成功
可以参考https://zhuanlan.zhihu.com/p/666647168 用deviceQuery检查





