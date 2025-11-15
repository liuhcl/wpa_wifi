## 文件说明
- wpa文件里的内容都是从wpa_supplicant源代码中移植过来的
- wps_connect.c为主函数，里面包含了连接，搜索和获取wifi状态等
## wpa_supplicant编译

首先运行

```shell
sudo apt install pkg-config bison flex libdbus-1-dev libnl-genl-3-200 libnl-genl-3-dev libnl-idiag-3-dev
```

**下面路径最好是绝对路径**

#### 1.1 编译libssl

libssl源码下载地址：https://www.openssl.org/source/。当前使用openssl-1.1.11。

解压源码包，在其目录下执行：

```shell
mkdir install
./config no-asm no-shared no-async --prefix=$PWD/install --cross-compile-prefix=arm-himix100-linux-
make CC=arm-himix100-linux-gcc
make install
```

#### 1.2 编译libnl

libnl提供应用层和驱动之间的IPC通信机制，当wpa_supplicant仅配置为使用Wext接口时，无需使用该库。参见 3. wpa_supplicant的裁剪 。

libnl源码下载地址：http://www.linuxfromscratch.org/blfs/view/svn/basicnet/libnl.html。当前使用libnl-3.5.0。

解压源码包，在其目录下执行：

```shell
mkdir install
./configure --host=arm-himix100-linux --prefix=$PWD/install --enable-static
make
make install
```

#### 1.3 编译expat

expat源码下载地址：https://sourceforge.net/projects/expat/files/expat/。当前使用expat-2.2.10。

解压源码包，在根目录下执行：

```shell
mkdir install
./configure --prefix=$PWD/install --host=arm-himix100-linux CC=arm-himix100-linux-gcc CXX=arm-himix100-linux-g++ --enable-shared --enable-static 
make
make install
```

#### 1.4 编译dbus

dbus源码下载地址：https://dbus.freedesktop.org/releases/dbus/。当前使用dbus-1.13.18。

解压源码包，在其目录下执行（expat路径需根据实际位置修改）：

```shell
export PKG_CONFIG_PATH=$PWD/../expat-2.2.10/_install/lib/pkgconfig/
mkdir _install
./configure --prefix=$PWD/install --host=arm-himix100-linux CC=arm-himix100-linux-gcc CXX=arm-himix100-linux-g++ --enable-shared --enable-static CFLAGS=-I../expat-2.2.10/_nstall/include LDFLAGS=-L../expat-2.2.10/install/lib --disable-tests
make
make install
```

#### 编译wpa_suplicant2.9

wpa_supplicant源码下载地址：[Index of /releases](https://w1.fi/releases/)。当前使用wpa_supplicant2.9。

解压源码包，在文件对应位置添加交叉编译的dbus、libssl和libnl路径（路径需要根据库的实际位置进行修改）：

环境变量放在Makefile文件中，只要能够参与到最终的编译连接过程即可。

```makefile
CFLAGS += -I../openssl-1.1.1i/install/include
LIBS   += -L../openssl-1.1.1i/install/lib

CFLAGS += -I../libnl-3.5.0/install/include
LIBS   += -L../libnl-3.5.0/install/lib

CFLAGS += -I../dbus-1.13.18/install/include
LIBS   += -L../dbus-1.13.18/install/lib

LDFLAGS += -pthread
```

保存退出，执行

```shell
mkdir install
cp defconfig .config
make CC=arm-himix100-linux-gcc
make install DESTDIR=$PWD/install/
```

