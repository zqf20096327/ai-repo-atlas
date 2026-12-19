# open-nvr/open-nvr

⭐ 291 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/open-nvr/open-nvr) · [官网](https://opennvr.org) · 组织维护

**自托管视频 AI 平台：在自有硬件上为摄像头接入任意模型**

OpenNVR 将 NVR 录像与 AI 推理结合：接入 ONVIF/RTSP 摄像头、Android 手机或本机摄像头进行录制与实时查看，通过统一契约让任意模型（检测、车牌、人脸、VLM）成为可热插拔的适配器，并附带 14 个应用（周界入侵、PPE、按描述搜索、可对话的摄像头 agent 等）。通过 git clone 加 start.sh 脚本以 Docker 部署，支持离线/气隙部署、模型指纹审计、MQTT discovery 集成 Home Assistant，并提供两个 PyPI SDK 供开发应用与适配器。AGPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一模型契约：任意模型经适配器接入，权重 SHA-256 指纹审计
- Tier-0 低帧率检测门控，仅在值得细看时唤醒重型模型
- 双网卡模式支持摄像头网络无外联路由，默认拒绝云出站
- ROS 2 桥接使机器人读取摄像头所见

## 适用场景

- 在自有硬件上为现有摄像头添加车牌、安全帽、入侵检测能力
- 气隙环境下部署不可外传视频的监控与 AI 系统
- 通过 Home Assistant MQTT discovery 接入家庭自动化
- 让机器人通过 ROS 2 获取视觉感知

## 场景标签

`语义搜索` `目标检测` `图像视频处理` · 领域:知识与检索

## 证据(README 行号)

> L7: OpenNVR is open-source video infrastructure for organisations and people who cannot hand their cameras to a vendor. 
> L115: |🧠|**An AI platform for cameras**|Any model behind a REST or WebSocket endpoint becomes a capability through a pub
> L116: |🛠️|**A product you build on**|Two Apache-2.0 SDKs on PyPI. Write a server-side application or an adapter for your

## 星数曲线

```mermaid
xychart-beta
    title "open-nvr/open-nvr 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 201 --> 299
    line [209, 211, 214, 215, 218, 220, 222, 223, 226, 228, 230, 232, 235, 239, 240, 241, 243, 244, 243, 252, 291]
```

2026-11-20 209 → 2026-12-19 291（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `496ac6ad5353` · [字段定义](../../DATASET.md)*
