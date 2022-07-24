docker run -v /home:/local -d -p 007:8080 ef77e359dc6a sleep 99d 

docker exec -it f49f3cacfd626f966ae9077318e71adcc02bb6288437dc3e3d21885fd900fa17 /bin/bash
220844861b2f ---faq模型

# 商业转载请联系作者获得授权，非商业转载请注明出处。
# For commercial use, please contact the author for authorization. For non-commercial use, please indicate the source.
# 协议(License)：署名-非商业性使用-相同方式共享 4.0 国际 (CC BY-NC-SA 4.0)
# 作者(Author)：潘少
# 链接(URL)：https://strikefreedom.top/archives/migrate-docker-installation-directory
# 来源(Source)：Strike Freedom

docker info | grep "Docker Root Dir"
'attention_mask'

pip install protobuf==3.20  -i http://pypi.douban.com/simple/ --trusted-host=pypi.douban.com/simple

/media/govid/新加卷1/linux-docker

 -i http://pypi.douban.com/simple/ --trusted-host=pypi.douban.com/simple

docker build --build-arg BASE=21.21 -f docker/Dockerfile -t torch_tensorrt:latest .

paddle 推理框架要求
protobuf package to 3.20.x or lower.

ImportError: /home/govid/miniconda3/envs/paddle-inference/lib/python3.7/site-packages/paddle/fluid/core_avx.so: undefined symbol: _dl_sym, version GLIBC_PRIVATE


# tensorrt命令
./trtexec --onnx=/home/govid/trt/onnx2trt/sentencetransformer-roberta-hinglish-small-with-mask.onnx --saveEngine=/home/govid/trt/onnx2trt/sentencetransformer-roberta-hinglish-small-with-mask.engine --workspace=1024



===========
= Summary =
===========

Driver:   Not Selected
Toolkit:  Installed in /usr/local/cuda-11.2/
Samples:  Installed in /home/govid/, but missing recommended libraries

Please make sure that
 -   PATH includes /usr/local/cuda-11.2/bin
 -   LD_LIBRARY_PATH includes /usr/local/cuda-11.2/lib64, or, add /usr/local/cuda-11.2/lib64 to /etc/ld.so.conf and run ldconfig as root

还是建议通过编辑/etc/profile来改PATH，也可以改家目录下的.bashrc(即：~/.bashrc)。
export PATH=/usr/local/cuda-11.2/bin:$PATH


我们可以在 ~/.bashrc 或者 ~/.bash_profile 中加入 export 语句，前者在每次登陆和每次打开 shell 都读取一次，后者只在登陆
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda-11.2/lib64
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda-11.2/lib64

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/govid/Downloads/TensorRT-8.4.1.5/lib


To uninstall the CUDA Toolkit, run cuda-uninstaller in /usr/local/cuda-11.2/bin
***WARNING: Incomplete installation! This installation did not install the CUDA Driver. A driver of version at least 460.00 is required for CUDA 11.2 functionality to work.
To install the driver using this installer, run the following command, replacing <CudaInstaller> with the name of this run file:
    sudo <CudaInstaller>.run --silent --driver

Logfile is /var/log/cuda-installer.log


在更换、安装cuda后，nvcc -V(或nvcc --version) 与nvidia-smi中显示的cuda版本不同。系统以哪一个cuda版本为准呢？
（答案：nvcc -V）

cuda版本不同的原因
CUDA有两个主要的API，runtime API(nvcc -V 显示的cuda)和driver API(nivdia-smi中显示的cuda)，两者都有相应的版本(例如8.0、9.0等)。对driver API的必要支持(e.g. libcuda.so on linux)，是由GPU驱动安装程序安装的。对runtime API(e.g. libcudart.so on linux, and also nvcc)的必要支持，是由CUDA工具包安装程序安装的(如cuda toolkit可能也捆绑安装GPU驱动程序，如下图)。
一般情况下，driver API版本与runtime API版本不相同。特别是GPU驱动程序是独立于CUDA工具包(i.e. the CUDA toolkit)下安装的。这样nvidia-smi中的cuda是由NVIDIA GPU 驱动包安装的，而不是由CUDA toolkit安装的。driver API版本的cuda，就与runtime API版本的cuda没有联系了。

因为由CUDA toolkit安装的cuda编译-驱动工具nvcc，总是会报告cuda运行时版本。nvcc不知道系统安装了什么驱动版本，甚至不知道系统是否安装了GPU驱动。

所以，这两个版本不必完全相同，因为它们反映了两种不同的cuda API。而且在大多数情况下，nvidia-smi报告的cuda版本在数值上等于或高于nvcc -V报告的cuda版本。

结论
在linux中，cuda实际使用版本以nvcc -V中的cuda版本为准。例如，如果nvidia-smi显示CUDA 10.2，而nvcc -V显示CUDA 10.1，则实际使用的是CUDA 10.1。

在Windows、docker、Anaconda中，同样适用上述情况。


tar zxvf  MY_NAME.tgz 


bash docker/build.sh --file docker/ubuntu-18.04.Dockerfile --tag tensorrt-ubuntu18.04-cuda11.2 --cuda 11.2.0


module 'common' has no attribute 'allocate_buffers_v2'
https://github.com/NVIDIA/TensorRT/tree/main/samples/python/common.py



3. 下载依赖包
cd gcc-9.2.0
./contrib/download_prerequisites

# 如果上述这一步卡住，无反应，可以考虑手动下载依赖包到GCC源码根目录。如下：
wget http://ftp.gnu.org/pub/gnu/gmp/gmp-6.1.0.tar.bz2
wget http://ftp.gnu.org/gnu/mpfr/mpfr-3.1.4.tar.bz2
wget http://ftp.gnu.org/gnu/mpc/mpc-1.0.3.tar.gz
wget http://gcc.gnu.org/pub/gcc/infrastructure/isl-0.18.tar.bz2




# 解压gmp-6.1.0.tar.bz2这个文件时，会报错，如下：

bzip2: Compressed file ends unexpectedly;
        perhaps it is corrupted?  *Possible* reason follows.
bzip2: Inappropriate ioctl for device
        Input file = (stdin), output file = (stdout)

It is possible that the compressed file(s) have become corrupted.
You can use the -tvv option to test integrity of such files.

You can use the `bzip2recover' program to attempt to recover
data from undamaged sections of corrupted files.

tar: Child returned status 2
tar: Error is not recoverable: exiting now

安装 bzip2 解压。

apt install bzip2



# 
该错误是由于缺少 C 编译器或编译脚本在$PATH变量中找不到一个 。所以第一件事是检查你是否安装了 C 编译器。在大多数情况下，它将是 GNU C 编译器。

运行以下命令以检查您是否安装了 GCC。

$ rpm -qa | grep gcc
没有？然后使用以下命令安装 GCC。



# apt-get install gcc
 gcc : Depends: cpp (= 4:9.3.0-1ubuntu2) but 4:11.2.0-1ubuntu1 is to be installed
E: Unable to correct problems, you have held broken packages.



