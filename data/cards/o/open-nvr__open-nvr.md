# open-nvr/open-nvr

⭐ 223 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/open-nvr/open-nvr) · [官网](https://opennvr.org) · 组织维护

**自托管摄像头 AI 平台：录制、接入任意模型、可审计**

OpenNVR 是开源视频基础设施，将 NVR（ONVIF/RTSP 接入、录制、WebRTC 实时查看）与摄像头 AI 平台合于一体：通过统一的开放契约把任意 AI 模型接入为检测/识别能力，附带 14 个可安装应用（入侵、越线、车牌等）和可对话的 agent。核心机制包括模型权重 SHA-256 指纹追踪、默认拒绝的离线/本地专属开关、双网卡暗摄像头网络、事件与证据存储及全程审计日志。依赖 Docker 运行，支持 Raspberry Pi 到 NVIDIA GPU 的分级硬件，提供 App SDK 与 Adapter SDK 两个 PyPI 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONVIF/RTSP 摄像头接入、录制与 WebRTC 实时查看，无 AI 配置也可用
- 通过开放契约将任意模型注册为能力，容器热插拔且权重指纹每分钟复核
- DEPLOYMENT_MODE=offline 与 AI_SOVEREIGNTY=local_only 双默认拒绝门控
- App SDK 与 Adapter SDK（Apache-2.0）发布于 PyPI

## 适用场景

- 在自有硬件上搭建不依赖厂商云的摄像头录制与 AI 检测系统
- 政府、医疗等需内网/物理隔离环境下运行视频 AI 并保留审计证据
- 通过 MQTT discovery 将摄像头与检测事件接入 Home Assistant
- 基于 SDK 为自有模型编写 adapter 接入摄像头平台

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: OpenNVR is open-source video infrastructure for organisations and people who cannot hand their cameras to a vendor. 
> L115: |🧠|**An AI platform for cameras**|Any model behind a REST or WebSocket endpoint becomes a capability through a pub
> L164: |🍓 Raspberry Pi 4/5, 4 GB|Recording, streaming, Tier-0 detection, zone / line / dwell apps|

## 星数曲线

```mermaid
xychart-beta
    title "open-nvr/open-nvr 星数(近 23 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 176 --> 227
    line [182, 183, 184, 186, 188, 192, 180, 198, 199, 201, 204, 205, 206, 208, 209, 211, 214, 215, 218, 220, 222, 223, 223]
```

2026-10-28 182 → 2026-11-30 223（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `66af97260294` · [字段定义](../../DATASET.md)*
