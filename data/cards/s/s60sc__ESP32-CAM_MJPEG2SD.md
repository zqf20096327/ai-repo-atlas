# s60sc/ESP32-CAM_MJPEG2SD

⭐ 1,823 · C++ · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/s60sc/ESP32-CAM_MJPEG2SD) · 个人维护

**给 ESP32-CAM 用户的移动侦测录像与 MJPEG 串流固件**

运行在 ESP32/ESP32S3 上的 Arduino 固件应用，将摄像头 JPEG 帧写入 SD 卡生成 AVI 录像，并向浏览器以 MJPEG 串流；支持摄像头或 PIR/雷达/加速度计触发移动侦测、延时与行车记录仪式连续录制、I2S/PDM 麦克风录音、云台舵机与灯光控制、RTSP 串流、Telegram/Email 报警、FTP/HTTPS/WebDAV 传输及 MQTT/Home Assistant 集成。需在 Arduino IDE 中编译烧录，PSRAM 需启用；ESP32 因堆空间限制无法开启全部功能，README 建议使用 ESP32S3 开发板。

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

- 移动侦测触发或连续录制，JPEG 合成 AVI 存 SD 卡并可浏览器回放
- 支持 PIR/雷达/加速度计等多触发源与 I2S/PDM 麦克风录音
- RTSP 串流、MQTT/Home Assistant 集成、Telegram/Email 报警
- 提供机器学习接口与多外设（舵机、步进电机、GNSS 等）支持

## 适用场景

- 搭一个写入 SD 卡的移动侦测安防摄像头
- 野外动物监测或火箭飞行录像
- FPV 车辆的摄像头遥控与录制
- 配合 Home Assistant 做摄像头联动

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Application for ESP32 / ESP32S3 with OV2640 / OV3660 / OV5640 / PY260 camera to record JPEGs to SD card as AVI files
> L19: * Interface for Machine Learning support.
> L39: The application enables video capture of motion detection or continuous recording. Examples include security camera

## 星数曲线

```mermaid
xychart-beta
    title "s60sc/ESP32-CAM_MJPEG2SD 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1787 --> 1826
    line [1790, 1791, 1790, 1792, 1794, 1797, 1798, 1800, 1803, 1808, 1810, 1809, 1810, 1812, 1813, 1818, 1823, 1823]
```

2026-11-18 1,790 → 2026-12-17 1,823（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6613bbfeaa22` · [字段定义](../../DATASET.md)*
