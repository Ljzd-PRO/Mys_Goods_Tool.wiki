# 常见问题

### SSH客户端无法跳转或复制人机验证链接

有如下几种解决方案
- 在本地运行本程序，配置好兑换计划后将用户数据文件（默认 `user_data.json`）拷贝至远程服务器，  
  远程服务器使用 `-m exchange-simple` 启动参数直接进入兑换模式
- 人机验证链接会输出至日志文件（默认 `logs/mys_goods_tool.log`），  
  因此可通过日志文件复制链接，然后在本地访问（可能需要更改链接中的主机名 `localhost`）

### Ubuntu 运行可执行文件报错

参考 [#91](https://github.com/Ljzd-PRO/Mys_Goods_Tool/issues/91)