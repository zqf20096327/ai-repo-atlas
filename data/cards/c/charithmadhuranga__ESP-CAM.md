# charithmadhuranga/ESP-CAM

⭐ 4 · C++ · MIT · 推送 2026-11-24 · [GitHub](https://github.com/charithmadhuranga/ESP-CAM) · 个人维护

**面向 AI-Thinker ESP32-CAM 的本地隐私安防摄像头固件**

为 AI-Thinker ESP32-CAM 开发板提供的本地化安防摄像头固件，不依赖云服务：通过浏览器查看经认证的 MJPEG 实时画面，内置 RTSP 服务器（Digest 认证、最多 3 个观看端）、快照与 AVI 录制存至 microSD 卡，并提供 96×96 灰度块比较的运动检测以触发录制、快照与 MQTT 事件。通过 MQTT discovery 与 Home Assistant 集成（8 个实体）。存储管理含按时间保留策略与 85% 容量上限。构建使用原生 ESP-IDF（PlatformIO），亦提供 GitHub Release 预编译固件用 esptool 刷写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RTSP 服务器：MJPEG over RTP，Digest 独立凭据，可与 VLC/NVR/Home Assistant 配合
- 运动检测：96×96 灰度块比较，可配置阈值，驱动录制/快照/MQTT 事件
- Home Assistant MQTT discovery 生成 8 个实体设备
- 本地优先：断网断云时摄像头仍自行采集、录制与管理媒体

## 适用场景

- 在家用 ESP32-CAM 搭建不经过云端的私有监控摄像头
- 接入 Home Assistant 实现移动侦测联动与远程查看
- 用 VLC/ffmpeg 直接消费摄像头的 RTSP 流

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **A private, local-first security camera firmware for the AI-Thinker ESP32-CAM**
> L35: |◎|**Motion detection**|96×96 grayscale block comparison with configurable thresholds; drives recording, snapshots 
> L40: |⚡|**Built for the hardware**|Native ESP-IDF (no Arduino), bounded queues everywhere, a single owner of camera buff

## 星数曲线

```mermaid
xychart-beta
    title "charithmadhuranga/ESP-CAM 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 low · 依据 README sha `68c4623bc2ad` · [字段定义](../../DATASET.md)*
