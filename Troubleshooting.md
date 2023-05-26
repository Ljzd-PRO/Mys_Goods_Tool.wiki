# ❓ 常见问题
**可展开侧边 Pages，预览所有常见的问题**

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

## 如何进行测试，保证到了兑换时间能够成功执行兑换

在图形界面中的测试兑换仅仅是测试兑换的**网络请求能否成功发出，使用的参数是否正确**，无法测试定时任务能否成功执行  
因此你可以手动进行测试：

1. 添加一个兑换计划，并退出程序
2. 打开用户数据文件（默认 `user_data.json`），建议使用代码编辑器如 [🔗VSCode](https://code.visualstudio.com/Download)
3. 生成未来的秒级时间戳，例如30分钟后的时间戳，你将测试到了这个时间能否成功发出兑换请求  
可使用一些第三方在线工具生成时间戳，例如 https://tool.lu/timestamp
4. 将 `exchange_plans`(类型为列表) 中 新添加的兑换任务对象 的  
`good` 字段下的 _`next_time` 以及 `sale_start_time`_ 字段改为上一步生成的时间戳

    例如下面 `exchange_plans` 中的 _`1684382400` 和 `1683975600`_（无关内容已省略）：
    ```json
    {
        "exchange_plans": [
            {
                "good": {
                    "type": 1,
                    "next_time": 1684382400,
                    "status": "not_in_sell",
                    "sale_start_time": "1683975600",
                    "time_by_detail": null,
                    "next_num": 10,
                    "account_exchange_num": 0,
                    "account_cycle_limit": 1,
                    "account_cycle_type": "forever",
                    "game_biz": "bbs_cn",
                    "game": "bbs",
                    "unlimit": false,
                    "name": null,
                    "goods_name": "\u3010\u7c73\u6e38\u793e\u3011\u9e4a\u5de7\u4f73\u610f\u7cfb\u5217 \u4e9a\u514b\u529b\u7acb\u724c",
                    "goods_id": "2023042711474",
                    "price": 13400,
                    "icon": "https://bbs-static.miyoushe.com/static/2023/04/27/53197e9c7e5e6d03176650d5ae0ee8c0_4716853998982683667.jpg"
                },
                "address": {
                    "...": "..."
                },
                "account": {
                    "...": "..."
                },
                "game_record": "..."
            },
            {
            "...": "..."
            }
        ],
        "...": "..."
    }
    ```
   修改为未来的 2023-05-13 02:20:00 的时间戳 `1683915600` ：
    ```json
    {
        "exchange_plans": [
            {
                "good": {
                    "type": 1,
                    "next_time": 1683915600,
                    "status": "not_in_sell",
                    "sale_start_time": "1683915600",
                    "time_by_detail": null,
                    "next_num": 10,
                    "account_exchange_num": 0,
                    "account_cycle_limit": 1,
                    "account_cycle_type": "forever",
                    "game_biz": "bbs_cn",
                    "game": "bbs",
                    "unlimit": false,
                    "name": null,
                    "goods_name": "\u3010\u7c73\u6e38\u793e\u3011\u9e4a\u5de7\u4f73\u610f\u7cfb\u5217 \u4e9a\u514b\u529b\u7acb\u724c",
                    "goods_id": "2023042711474",
                    "price": 13400,
                    "icon": "https://bbs-static.miyoushe.com/static/2023/04/27/53197e9c7e5e6d03176650d5ae0ee8c0_4716853998982683667.jpg"
                },
                "address": {
                    "...": "..."
                },
                "account": {
                    "...": "..."
                },
                "game_record": "..."
            },
            {
            "...": "..."
            }
        ],
        "...": "..."
    }
    ```
5. 启动程序，进入兑换模式，等待程序完成兑换。  
   如果无法成功执行，可查看日志分析原因。如果不知道原因，可以前往 [🔗issues](https://github.com/Ljzd-PRO/Mys_Goods_Tool/issues)
   报告问题。

## 人机验证完成后 发送短信验证码失败 或 卡在加载中

这是由于米哈游使用了极验第四代 GT4 人机验证，  
目前程序中已经更新至 GT4，但测试发现实际上验证结果数据不被米哈游服务器接受，无法发送验证码。
> 详情：https://github.com/Ljzd-PRO/Mys_Goods_Tool/issues/105#issuecomment-1552727784

目前暂时无法解决，但你可以前往 [🔗米哈游通信证页面](https://user.mihoyo.com/#/login/captcha) 手动发送验证码，发送后*
*不要在网页上使用验证码**登录，而是**把验证码输入到程序**中进行登录。

## 抢不到商品
- 可打开用户数据文件（默认 `user_data.json`），修改其中的 `preference`.`exchange_latency` 为 `0`，即不延迟兑换
- 可修改用户数据文件里的 `preference`.`exchange_thread_count`，即兑换线程，可适当增大其数值

## 人机验证后卡在发送验证码
- 目前无解，但可以前往 [🔗米哈游通信证登录页](https://user.mihoyo.com/#/login/captcha) 手动获取短信验证码，但不要在网页上使用验证码登录，而是把验证码填入程序对应文本框中进行登录

## 其它

> 测试兑换的时候，建议不要随便拿 摩拉 之类的商品兑换，不然就真的兑换了，原因...它们很少被抢完