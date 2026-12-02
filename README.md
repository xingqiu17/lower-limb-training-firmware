# 下肢反应与肌力训练设备固件

本仓库包含两套独立构建的 ESP-IDF 固件。主控端管理训练流程，通过灯带和音频反馈进度。感知端采集足部的惯性数据，在本地判断动作状态，并通过 ESP-NOW 将结果回传给主控端。

## 仓库结构

| 工程 | 芯片 | 主要职责 |
| --- | --- | --- |
| [主控端 `primary_device`](primary_device/README.md) | ESP32-S3 | 处理按键和音量输入，控制训练、灯带和音频，管理配对与连接 |
| [感知端 `sub_device`](sub_device/README.md) | ESP32-C3 | 采集 MPU6050 数据，识别动作并回传完成状态或计数 |

每套工程的 `main/` 包含应用代码，`components/` 包含本地组件，`sdkconfig` 和 `dependencies.lock` 记录构建配置及依赖。当前主控固件一次配对一个感知端，联调使用一块主控板和一块感知板。

## 构建和联调

1. 激活 ESP-IDF 5.5.1 环境，执行 `idf.py --version` 确认。首次构建时，ESP-IDF Component Manager 会按锁文件解析组件依赖。
2. 分别进入 `primary_device/` 和 `sub_device/`，在各自目录执行 `idf.py build`。两个目录已保留对应芯片的 `sdkconfig`。
3. 确认接线后，在两个工程目录分别对相应板卡执行 `idf.py -p COMx flash monitor`。将 `COMx` 换成实际串口，例如 Windows 的 `COM5` 或 Linux 的 `/dev/ttyUSB0`。监视器波特率为 `115200`。
4. 先给感知端上电，等待其进入 ESP-NOW 待机，再短按主控端电源键。配对就绪后，主控自动从动作 1 开始训练。可对照感知端的 `SLAVE_READY` 和主控端的 `training link ready` 日志确认连接。
5. 观察动作完成或计数日志，并检查主控灯带和音频提示。接线和故障排查见各工程说明。
