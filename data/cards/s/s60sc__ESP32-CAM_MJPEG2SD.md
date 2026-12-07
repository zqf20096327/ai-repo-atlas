# s60sc/ESP32-CAM_MJPEG2SD

⭐ 1,809 · C++ · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/s60sc/ESP32-CAM_MJPEG2SD) · 个人维护

**ESP32 摄像头动态捕捉应用：录像存 SD 卡并流式传输**

运行于 ESP32/ESP32S3 与 OV2640/OV3660/OV5640/PY260 摄像头的 Arduino 应用，将运动检测或连续录像的 JPEG 帧合并保存为 SD 卡上的 AVI 文件，并向浏览器回放 MJPEG 流；配备麦克风时可同时生成 WAV 音频。支持 PIR/雷达/加速度计触发、RTSP 服务、时间 lapse 与行车记录仪式连续录像，以及 FTP/HTTPS/WebDAV 传输、MQTT 与 Home Assistant 集成。需在 Arduino IDE 中编译烧录，编译要求 arduino-esp32 核心 v3.1.1 以上并启用 PSRAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运动检测由摄像头本身或 PIR/雷达/加速度计/声音传感器触发
- 录像保存为按日期分文件夹的 AVI 文件，支持正确帧率回放
- RTSP 服务器同时串流视频、音频与字幕，并支持 NVR 并发串流
- 支持摄像头云台舵机、遥测记录、以太网接口与多设备 Camera Hub

## 适用场景

- 搭建基于 ESP32-CAM 的安防监控摄像头
- 野外 wildlife 监测或火箭飞行记录
- FPV 车辆远程控制与遥测
- 通过 Home Assistant/MQTT 接入智能家居

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Application for ESP32 / ESP32S3 with OV2640 / OV3660 / OV5640 / PY260 camera to record JPEGs to SD card as AVI files
> L19: * Interface for Machine Learning support.
> L26: The ESP32 cannot support all of the features as it will run out of heap space. For better functionality and perform

## 星数曲线

```mermaid
xychart-beta
    title "s60sc/ESP32-CAM_MJPEG2SD 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1761 --> 1814
    line [1765, 1780, 1781, 1782, 1783, 1786, 1788, 1790, 1791, 1790, 1792, 1794, 1797, 1798, 1800, 1803, 1808, 1810, 1809, 1809]
```

2026-11-07 1,765 → 2026-12-07 1,809（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5a06bf028db3` · [字段定义](../../DATASET.md)*
