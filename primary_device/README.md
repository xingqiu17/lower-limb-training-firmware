# 主控端固件（ESP32-S3）

主控端负责启动和切换训练动作，处理按键和音量输入，通过 NeoPixel 和 DY-SV5W 音频模块提供反馈。它使用 ESP-NOW 唤醒并配对感知端，接收动作完成状态或计数，并通过心跳监测连接。

## 工程结构

| 路径 | 用途 |
| --- | --- |
| [`main/app_main.c`](main/app_main.c) | 程序入口、训练流程、动作和音轨映射、连接恢复 |
| [`main/espnow_sr.c`](main/espnow_sr.c)、[`main/state_machine.c`](main/state_machine.c) | 配对、训练命令、数据回传，以及主控状态转换 |
| [`main/audio_play.c`](main/audio_play.c) | 音频模块控制、BUSY 信号、训练按键和 EC11 音量旋钮 |
| [`main/neopixel_ctrl.cpp`](main/neopixel_ctrl.cpp) | 灯带的进度显示和动作指示 |
| [`main/low_power/`](main/low_power/) | 电源键与轻睡眠唤醒 |
| [`components/`](components/) | 本地 ESP-NOW、Adafruit NeoPixel 和 DY-SV5W 组件 |
| [`sdkconfig`](sdkconfig)、[`dependencies.lock`](dependencies.lock) | ESP32-S3 构建配置与依赖锁文件 |

## 硬件和默认接线

| 信号 | ESP32-S3 引脚 | 说明 |
| --- | --- | --- |
| NeoPixel 数据 | GPIO1 | 固件按 13 颗像素配置 |
| DY-SV5W UART1 | TX GPIO17、RX GPIO18 | 交叉连接到模块的 RX、TX，9600 baud，8N1 |
| DY-SV5W BUSY | GPIO8 | 连接模块的播放状态输出，训练流程使用该信号判断播放结束 |
| 训练按键 1～4 | GPIO7、GPIO6、GPIO5、GPIO4 | 低电平有效，按键顺序与动作编号对应 |
| EC11 编码器 A、B | GPIO10、GPIO9 | 旋转调节音量 |
| 电源键 | GPIO13 | 低电平有效，短按开机或关机 |

连接信号地，并按所用模块的规格供电。音频文件需另行准备并预先装入 DY-SV5W 模块。固件按音轨索引播放，所用编号见 [`app_main.c`](main/app_main.c) 中的 `s_music_trigger_table` 和各播放调用。

## 构建、烧录和使用

在已激活 ESP-IDF 5.5.1 的终端中，从本工程目录执行：

```sh
idf.py build
idf.py -p COMx flash monitor
```

将 `COMx` 换成主控板串口。工程配置为 ESP32-S3、2 MB Flash，监视器波特率为 `115200`。

1. 给感知端上电，使其进入待机。主控端上电后默认进入轻睡眠，短按 GPIO13 电源键唤醒。
2. 等待串口出现 `training link ready`，主控会从动作 1 自动开始。配对就绪且训练空闲时，可以用训练按键选择起始动作。
3. 通过灯带和音频观察训练反馈。再次短按电源键可结束运行，主控会通知感知端进入低功耗状态。

如果主控一直等待配对，先确认感知端完成启动，并检查双方是否处于同一无线信道。如果配对成功但训练停在播放环节，检查音轨索引、UART 接线和 BUSY 信号。

[返回仓库首页](../README.md) · [感知端固件](../sub_device/README.md)
