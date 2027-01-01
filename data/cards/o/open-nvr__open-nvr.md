# open-nvr/open-nvr

⭐ 318 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/open-nvr/open-nvr) · [官网](https://opennvr.org) · 组织维护

**自托管视频 AI 平台：让现有摄像头运行本地 AI 检测与应用**

面向无法把摄像头交给厂商的组织，提供开源视频基础设施：以 NVR 方式录制与直播 ONVIF/RTSP 摄像头流，通过统一契约把任意 AI 模型接入为检测能力，并附带车牌识别、PPE、入侵、按描述搜索、可对话摄像头 agent 等应用，支持通过 ROS 2 桥接供机器人读取。模型权重做 SHA-256 指纹登记，默认本地离线运行，双网卡模式可将摄像头网络与外网隔离。安装只需 Docker 与两条命令；许可为 AGPL v3，两个 SDK 以 Apache-2.0 发布在 PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一模型契约：检测器/VLM 可热插拔替换，权重做 SHA-256 指纹与权限登记
- 两条命令安装，仅需 Docker，默认本地运行，支持 air-gapped 与双网卡摄像头隔离
- 14 个可安装应用（入侵、车牌、门铃、对讲 agent 等）与 App/Adapter 两个 PyPI SDK
- 支持 Raspberry Pi 到 NVIDIA GPU 的分级硬件，Tier-0 低帧率检测唤醒重模型

## 适用场景

- 把已有 ONVIF/RTSP 摄像头接入本地 AI 检测与录像
- 在无法外联的内网/隔离站点部署带审计的视频 AI
- 通过 MQTT discovery 把摄像头与告警接入 Home Assistant
- 给机器人/无人机提供 ROS 2 视觉感知输入

## 场景标签

`目标检测` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: OpenNVR is open-source video infrastructure for organisations and people who cannot hand their cameras to a vendor. 
> L115: |🧠|**An AI platform for cameras**|Any model behind a REST or WebSocket endpoint becomes a capability through a pub
> L119: pip install opennvr-app-sdk        # write an application: your rule on the platform's events

## 星数曲线

```mermaid
xychart-beta
    title "open-nvr/open-nvr 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 217 --> 327
    line [226, 228, 230, 232, 235, 239, 240, 241, 243, 244, 243, 252, 291, 296, 298, 300, 303, 306, 310, 311, 316, 318]
```

2026-12-02 226 → 2027-01-01 318（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1d95d77138b9` · [字段定义](../../DATASET.md)*
