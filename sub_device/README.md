# 感知端固件（ESP32-C3）

感知端读取 MPU6050 的姿态与加速度数据，按主控端下发的模式执行本地动作识别。坐姿绷脚和坐姿抬腿模式回传完成状态，踏步和高抬腿模式回传计数。感知端通过 ESP-NOW 接收控制命令，并在连接期间发送心跳。

## 工程结构

| 路径 | 用途 |
| --- | --- |
| [`main/main.cpp`](main/main.cpp) | 程序入口、I²C 和 DMP 初始化、采样任务、连接和模式管理 |
| [`main/detection_algorithm.cpp`](main/detection_algorithm.cpp)、[`main/detection_types.h`](main/detection_types.h) | 动作判断逻辑和采样数据类型 |
| [`main/mpu_calib.cpp`](main/mpu_calib.cpp) | 校准 MPU6050，并在 NVS 中保存和读取偏移量 |
| [`main/espnow_sr.cpp`](main/espnow_sr.cpp) | ESP-NOW 数据帧和消息收发 |
| [`components/`](components/) | 本地 ESP-NOW、MPU6050 和 I2Cdev 组件 |
| [`sdkconfig`](sdkconfig)、[`dependencies.lock`](dependencies.lock) | ESP32-C3 构建配置与依赖锁文件 |

## MPU6050 接线

| MPU6050 信号 | ESP32-C3 接线 |
| --- | --- |
| SDA | GPIO2 |
| SCL | GPIO3 |
| AD0 | 低电平，I²C 地址为 `0x68` |
| GND | 与 ESP32-C3 共地 |
| VCC | 按实际 MPU6050 模块的供电要求连接 |

固件使用 I²C0，时钟为 100 kHz。接线参数由 [`main.cpp`](main/main.cpp) 中的 `I2C_MASTER_*` 宏指定，改线时应同步更新这些宏。

## 构建、烧录和使用

在已激活 ESP-IDF 5.5.1 的终端中，从本工程目录执行：

```sh
idf.py build
idf.py -p COMx flash monitor
```

将 `COMx` 换成感知板串口。工程配置为 ESP32-C3、2 MB Flash，监视器波特率为 `115200`。

1. 首次上电时保持传感器静止，等待校准结束。固件会将校准偏移量写入 NVS，后续启动可复用。
2. 确认串口出现 `DMP ready` 和待机日志后，短按主控端电源键，使主控发送 ESP-NOW 唤醒和配对指令。出现 `SLAVE_READY` 表示感知端已完成配对。
3. 在主控发出训练指令后，按当前模式进行动作联调。串口可观察模式切换，以及 `SIT_ANKLE COMPLETE`、`SIT_LIFT COMPLETE` 或 `STEP ++` 等日志。

如果出现 `MPU6050 testConnection failed`，检查 SDA、SCL、共地和 `0x68` 地址设置。如果一直待机，检查主控是否已唤醒，以及两端是否处于同一无线信道。

[返回仓库首页](../README.md) · [主控端固件](../primary_device/README.md)
