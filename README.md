# NVIDIA Jetson Nano A02

## 第一步先联网
> 插无线网卡，先联网，然后试试能否进入
```
www.baidu.com
```
> 自带的google浏览器要科学上网肯定是进不去的

## SSH连接或接显示屏
> SSH操作终端输入命令
```
ifconfig
```
> 找ipv4，然后PC打开MobaXterm点左上角的Session，用ipv4进行连接

## 配置CUDA
> .bashrc存着环境变量，在这里添加路径
```
export LD_LIBRARY_PATH=/usr/local/cuda/lib64
export PATH=$PATH:/usr/local/cuda/bin
export CUDA_HOME=/usr/local/cuda
export OPENBLAS_CORETYPE=ARMV8
alias python=python3.6
alias python3=python3.6
export CUDA_HOME=/usr/local/cuda-10.2
export LD_LIBRARY_PATH=/usr/local/cuda-10.2/lib64:$LD_LIBRARY_PATH
export PATH=/usr/local/cuda-10.2/bin:$PATH
```
> 改完记得更新
```
source ~/.bashrc
```
> 可以查看自己的cuda
```
nvcc -V
```


## 安装conda
### Miniconda、miniforge用不了，可以试试Archiconda3
> https://github.com/Archiconda/build-tools/releases
> 下载后只需要运行以下命令安装
```
bash Archiconda3-0.2.3-Linux-aarch64.sh
```
>然后创建新环境，建议python3.6
```
conda create -n p36 python=3.6
```
>记得激活环境
```
conda activate p36
```

## Pytorch的安装教程
> https://blog.csdn.net/python_yjys/article/details/145382546（orin的教程，不完全适用）

## 英伟达Pytorch下载地址
> https://forums.developer.nvidia.com/t/pytorch-for-jetson/72048
> 先用jtop命令查看自己的jetpack信息（jp版本）cuda信息（一般是10.2）
```
jtop
```
> 以及python版本
```
python --version
```
> 安装依赖
```
sudo apt install libopenblas-dev
sudo cp /usr/include/cudnn*.h /usr/local/cuda/include
sudo cp /usr/lib/aarch64-linux-gnu/libcudnn* /usr/local/cuda/lib64
```
> 推荐torch-1.7.0-cp36-cp36m-linux_aarch64.whl
```
pip install torch-1.7.0-cp36-cp36m-linux_aarch64.whl
```

## 测试是否能够使用pytorch
> 先运行python，然后在交互窗口输入（逐行测试）
```
import torch
torch.cuda.is_available()
device = torch.device("cuda:0" if (torch.cuda.is_available() and ngpu > 0) else "cpu")
print(device)
print(torch.cuda.get_device_name(0))
print(torch.rand(3,3).cuda()) 
```
> 没报错就是没问题

## 报错libmpi_cxx.so.20: cannot open shared object file: No such file or directory
> 可能是没找到，或者文件缺失
> 先查看版本
```
mpiexec --version
```
> 有输出就是有这个库，没输出建议安装一下

> 查找自己是否有libmpi_cxx.so.20，先安装一个库
```
sudo apt install mlocate
```
> 然后运行
```
locate libcublas.so.11
```
> 有输出的话可以把文件复制到/usr/local/cuda-10.2/lib64路径下，这样torch就能找到了
> 啥都没输出说明缺失了，可以下载 OpenMPI 2.1.6并编译
```
cd ~/Downloads
wget https://download.open-mpi.org/release/open-mpi/v2.1/openmpi-2.1.6.tar.gz
tar -xzf openmpi-2.1.6.tar.gz
cd openmpi-2.1.6
```
>配置和编译
```
./configure --prefix=/usr/local/openmpi-2.1.6
make -j$(nproc)
sudo make install
```
>设置环境变量
```
echo 'export PATH=/usr/local/openmpi-2.1.6/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/openmpi-2.1.6/lib:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```
> 然后再测试一下import torch，应该就没问题了

## 不喜欢Ubuntu 18.04可以按照以下教程升级到20.04
```
https://blog.csdn.net/dbs2875337793/article/details/140726940
```

### 中科大源（建议不换源，原本的英伟达源是可以用的，只是需要联网，时钟没同步可以插网线，同步完拔掉就行）
```
deb https://mirrors.ustc.edu.cn/ubuntu/ bionic main restricted universe multiverse
deb-src https://mirrors.ustc.edu.cn/ubuntu/ bionic main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ bionic-updates main restricted universe multiverse
deb-src https://mirrors.ustc.edu.cn/ubuntu/ bionic-updates main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ bionic-backports main restricted universe multiverse
deb-src https://mirrors.ustc.edu.cn/ubuntu/ bionic-backports main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ bionic-security main restricted universe multiverse
deb-src https://mirrors.ustc.edu.cn/ubuntu/ bionic-security main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ bionic-proposed main restricted universe multiverse
deb-src https://mirrors.ustc.edu.cn/ubuntu/ bionic-proposed main restricted universe multiverse
```
