# open-nvr/open-nvr

⭐ 300 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/open-nvr/open-nvr) · [官网](https://opennvr.org) · 组织维护

**自托管摄像头视觉 AI 平台：录像、接入任意模型、即装应用**

面向无法将摄像头交给供应商的组织与个人的开源视频基础设施：以 NVR 形式录制与直播 ONVIF/RTSP 流，通过一个公开契约将任意模型（REST/WebSocket 端点）注册为能力，附带 14 个可安装应用（车牌、入侵、徘徊、门铃、对讲 agent 等）。模型权重以 SHA-256 指纹追踪，默认拒绝云端路由，支持离线/气隙部署与双网卡隔离相机网络。安装仅需 Docker 与 start.sh；应用与适配器通过 PyPI 上的两个 Apache-2.0 SDK 编写。本体是 AI 平台，模型能力经适配器接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意模型经 REST/WebSocket 端点通过公开契约接入，权重以 SHA-256 指纹并每分钟复检
- 默认拒绝云端与非本地模型（DEPLOYMENT_MODE=offline / AI_SOVEREIGNTY=local_only），支持气隙与双网卡隔离
- 14 个可安装应用与可对话的摄像头 agent；Tier-0 低帧率检测唤醒重型模型
- 两个 Apache-2.0 SDK（opennvr-app-sdk / opennvr-adapter-sdk）用于写应用与模型适配器

## 适用场景

- 把已有 IP 摄像头接入自建的目标检测/车牌识别流水线，无需采购新硬件
- 在政府/医疗等不能外联的场景离线部署视频 AI 并保留审计日志
- 通过 MQTT discovery 把摄像头区域和应用接入 Home Assistant
- 用 ROS 2 让机器人读取摄像头识别结果

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: OpenNVR is open-source video infrastructure for organisations and people who cannot hand their cameras to a vendor. 
> L115: |🧠|**An AI platform for cameras**|Any model behind a REST or WebSocket endpoint becomes a capability through a pub

## 星数曲线

```mermaid
xychart-beta
    title "open-nvr/open-nvr 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 206 --> 308
    line [214, 215, 218, 220, 222, 223, 226, 228, 230, 232, 235, 239, 240, 241, 243, 244, 243, 252, 291, 296, 298, 300]
```

2026-11-23 214 → 2026-12-22 300（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `eaafa3ffdbad` · [字段定义](../../DATASET.md)*
