# ⚙️ 偏好设置说明

默认配置下基本上可以正常使用，如果需要修改配置，可以参考 [`mys_goods_tool/user_data.py`](https://github.com/Ljzd-PRO/Mys_Goods_Tool/blob/stable/mys_goods_tool/user_data.py)
进行配置。

默认配置文件路径为 `./user_data.json`，可以通过 `-c` 或 `--conf` 参数指定配置文件路径。

默认日志文件路径为 `./logs/mys_goods_tool.log`，可以通过修改配置文件中的偏好设置来指定日志输出路径。

**若修改了 `device_config`, `salt_config`，则需要将 `preference.override_device_and_salt` 设置为 `True`。**  
即读取用户数据文件中的 `device_config` 设备配置 和 `salt_config` 配置而不是默认配置