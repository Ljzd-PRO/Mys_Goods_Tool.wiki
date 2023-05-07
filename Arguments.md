# 🪄 启动参数说明

`%(prog)s` 即为程序路径

```shell
Mys_Goods_Tool
使用说明:
%(prog)s [-m <运行模式>] [-c <用户数据文件路径>]
选项:
    -h, --help 显示此帮助信息
    -m, --mode <参数> 指定运行模式
        guide TUI指引模式 包含登陆绑定 管理兑换计划和开始兑换等功能 默认
        exchange-simple 兑换模式 无TUI界面 仅输出日志文本
    -c, --conf <参数> 指定用户数据文件路径
例如:
    ./Mys_Goods_Tool -m exchange-simple -c ./workplace/user_data.json
        通过该命令运行本程序 将读取 ./workplace/user_data.json 用户数据文件 并直接进入无TUI界面的兑换模式 等待到达兑换时间并执行兑换
    ./Mys_Goods_Tool
        通过该命令运行本程序或直接双击打开程序 将读取程序目录下的用户数据文件user_data.json 并提供登录绑定 管理兑换计划等功能
```