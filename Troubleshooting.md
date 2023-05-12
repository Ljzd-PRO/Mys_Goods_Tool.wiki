# ❓ 常见问题

## SSH客户端无法跳转或复制人机验证链接

有如下几种解决方案
- 在本地运行本程序，配置好兑换计划后将用户数据文件（默认 `user_data.json`）拷贝至远程服务器，  
  远程服务器使用 `-m exchange-simple` 启动参数直接进入兑换模式
- 人机验证链接会输出至日志文件（默认 `logs/mys_goods_tool.log`），  
  因此可通过日志文件复制链接，然后在本地访问（可能需要更改链接中的主机名 `localhost`）

## Ubuntu 运行可执行文件报错 `version 'GLIBC_2.xx' not found`

- 参考 [#91](https://github.com/Ljzd-PRO/Mys_Goods_Tool/issues/91)
- 运行 `v2.0.0` - `v2.0.2` 版本构建的可执行文件可能出现`version 'GLIBC_2.35' not found`，因为构建时使用的是 Ubuntu 22.04，这种情况是类似的

### 概述
例如可能会出现
```shell
(mys) root@localhost:~/mys# tree
.
├── dist
│  └── Mys_Goods_Tool
├── Mys_Goods_Tool_v2-Linux-x86_64.zip
└── README.md
(mys) root@localhost:~/mys# cd dist/
(mys) root@localhost:~/mys/dist# ./Mys_Goods_Tool
[3980] Error loading Python lib '/tmp/_ABCD/libpython3.11.so.1.0': dlopen: /lib/x86_64-linux-gnu/libm.so.6: version `GLIBC_2.31' not found (required by /tmp/_ABCD/libpython3.11.so.1.0)
```

报错和 Ubuntu / Debian 版本有关，一般是系统版本低于可执行程序构建时所用的系统，GitHub Actions 的最低版本运行时是 **Ubuntu 20.04**  
（v2.0.0 - v2.0.2 版本构建时使用的是 Ubuntu 22.04）
> 🔗支持的运行器和硬件资源  
> https://docs.github.com/zh/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources

低版本的系统缺少高版本的 glibc，因此需要安装高版本的 glibc

**注意：尽量不要从源码编译安装 glibc，有风险**

### 解决方法

1. 可以找到来自 Ubuntu 20.04 的 2.31 版本的 libc6  
  https://packages.ubuntu.com/focal/libc6

2. 安装 libc6 的话，添加 20.04 的源然后再安装会比较好，而不是下载包文件
    > 如果您正在运行 Ubuntu，请尽量使用像 aptitude 或者 synaptic 一样的软件包管理器，代替人工手动操作的方式从这个网页下载并安装软件包。
    > 
    > 您可以使用以下列表中的任何一个源镜像只要往您的 /etc/apt/sources.list 文件中像下面这样添加一行:
    > 
    > deb http://security.ubuntu.com/ubuntu focal-security main 

    请使用最终确定的源镜像替换 security.ubuntu.com/ubuntu。  
    然后运行命令安装：
    ```shell
    sudo apt update && sudo apt install libc6
    ```

3. 查看是否多出了`GLIBC_2.31`
    ```shell
    strings /lib/x86_64-linux-gnu/libc.so.6 | grep GLIBC_
    ```
   
## 图形界面的兑换模式到了时间不会执行兑换

- 参考 [#92](https://github.com/Ljzd-PRO/Mys_Goods_Tool/issues/92)

请更新至 [🔗v2.0.3 及以上版本](https://github.com/Ljzd-PRO/Mys_Goods_Tool/releases/latest)。

## Windows 10 终端图形界面无法正常显示

可前往 Microsoft Store 应用商店安装 [🔗Windows Terminal](https://www.microsoft.com/store/productId/9N0DX20HK701)，Windows Terminal 在 Windows 11 上是默认终端软件，拥有精美的图形界面和字体。

## 其它

> 测试兑换的时候，建议不要随便拿 摩拉 之类的商品兑换，不然就真的兑换了，原因...它们很少被抢完