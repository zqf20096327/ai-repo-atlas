# open-nvr/open-nvr

⭐ 232 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/open-nvr/open-nvr) · [官网](https://opennvr.org) · 组织维护

**自托管视频 AI 平台：在自有硬件上为已有摄像头运行 AI 模型**

开源视频基础设施，分三部分：完整 NVR（ONVIF/RTSP 录制与实时画面）、摄像头 AI 平台（通过统一契约将任意模型接入为能力，附 14 个可安装应用与可对话的摄像头 agent）、以及两个 Apache-2.0 SDK 供编写应用与适配器。安全机制包括默认拒绝的离线/本地模型策略、双网卡隔离模式、模型权重 SHA-256 指纹校验与审计日志。通过 git clone 加 start.sh 脚本以 Docker 部署，支持树莓派、mini-PC、NVIDIA GPU 与 Apple Silicon。AGPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONVIF/RTSP 录制 + 统一模型契约接入检测、车牌、人脸、姿态、开放词汇搜索等能力
- 默认拒绝云路由与本地模型策略（DEPLOYMENT_MODE/AI_SOVEREIGNTY），支持完全离线部署
- 模型权重 SHA-256 指纹每分钟复核，变更触发告警并记录审计
- 双 Apache-2.0 SDK（opennvr-app-sdk / opennvr-adapter-sdk）发布于 PyPI

## 适用场景

- 在隔离网络中为政府/医疗机构自托管摄像头录制与 AI 分析
- 通过 Home Assistant MQTT discovery 接入家庭摄像头区域告警
- 为机器人通过 ROS 2 桥接读取摄像头检测结果
- 基于 SDK 为自有模型编写适配器并接入平台

## 场景标签

`目标检测` `语义搜索` `人脸识别` · 领域:知识与检索

## 证据(README 行号)

> L7: OpenNVR is open-source video infrastructure for organisations and people who cannot hand their cameras to a vendor. 
> L115: |🧠|**An AI platform for cameras**|Any model behind a REST or WebSocket endpoint becomes a capability through a pub
> L116: |🛠️|**A product you build on**|Two Apache-2.0 SDKs on PyPI. Write a server-side application or an adapter for your

## 星数曲线

```mermaid
xychart-beta
    title "open-nvr/open-nvr 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 175 --> 237
    line [180, 198, 199, 201, 204, 205, 206, 208, 209, 211, 214, 215, 218, 220, 222, 223, 226, 228, 230, 232, 232]
```

2026-11-07 180 → 2026-12-07 232（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fe911dbb78b2` · [字段定义](../../DATASET.md)*
