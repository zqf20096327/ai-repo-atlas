# s60sc/ESP32-CAM_MJPEG2SD

⭐ 1,823 · C++ · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/s60sc/ESP32-CAM_MJPEG2SD) · 个人维护

**ESP32-CAM 固件：运动侦测录像存 SD 卡并 MJPEG 推流**

运行于 ESP32/ESP32S3 开发板的 Arduino 固件应用：将摄像头 JPEG 帧写入 SD 卡为 AVI 文件，并向浏览器以 MJPEG 流回放；可经 PIR/雷达/加速度计或相机本身触发运动侦测，支持连续录像（延时摄影/行车记录仪式）、I2S/PDM 麦克风录音、云台舵机控制、RTSP 服务、Telegram/Email 告警、FTP/HTTPS/WebDAV 传输及 Home Assistant 集成。安装方式为下载源码至 Arduino IDE 编译烧录；ESP32 内存有限，部分功能需 ESP32S3 板。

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

- 运动侦测或连续录像，JPEG 存 SD 卡为 AVI 并支持正确帧率回放
- RTSP 服务同时推流视频、音频与字幕至浏览器或 NVR
- 支持 MQTT/Home Assistant 集成、OTA 更新与多设备 Camera Hub
- 提供机器学习接口、摄影测量采集与对讲功能

## 适用场景

- 搭建家用安防摄像头并在浏览器回看录像
- 野外野生动物监测或火箭飞行记录
- FPV 遥控车辆的视频回传与控制
- 延时摄影或行车记录仪式连续录像

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L19: * Interface for Machine Learning support.
> L41: The application enables video capture of motion detection or continuous recording. Examples include security camera

## 星数曲线

```mermaid
xychart-beta
    title "s60sc/ESP32-CAM_MJPEG2SD 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1787 --> 1826
    line [1791, 1790, 1792, 1794, 1797, 1798, 1800, 1803, 1808, 1810, 1809, 1810, 1812, 1813, 1818, 1823, 1823]
```

2026-11-19 1,791 → 2026-12-18 1,823（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a45981d5798b` · [字段定义](../../DATASET.md)*
