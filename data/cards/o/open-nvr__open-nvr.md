# open-nvr/open-nvr

⭐ 252 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/open-nvr/open-nvr) · [官网](https://opennvr.org) · 组织维护

**面向已有摄像头的自托管视觉 AI 平台：录像+可插拔模型**

开源视频基础设施，对接 ONVIF/RTSP 摄像头、Android 手机或本机摄像头，提供录像、直播流与常开检测器；任何模型经 REST/WebSocket 端点通过统一契约注册为能力，附带 14 个应用（车牌、PPE、入侵、按描述搜索、可对话的摄像头 agent）与 ROS 2 桥。默认本地运行，支持双网卡隔离与离线部署，模型权重以 SHA-256 指纹并审计。通过 git clone 加 start.sh 的 Docker 栈运行，另在 PyPI 提供两个 Apache-2.0 SDK 供编写应用与适配器。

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

- 任何模型经统一契约成为可热插拔、指纹追踪的适配器
- 14 个预置应用与可对话摄像头 agent，支持 ROS 2 桥接机器人
- DEPLOYMENT_MODE=offline 与 AI_SOVEREIGNTY=local_only 双默认拒绝门
- Tier-0 低帧率子流检测按需唤醒重型模型，可跑在树莓派上

## 适用场景

- 把已有 ONVIF/RTSP 摄像头接入本地 AI 检测与告警
- 在隔离网络内自托管视频监控并保持模型可审计
- 给机器人/无人机接入 ROS 2 视觉能力
- 用 SDK 为自己的模型编写适配器接入平台

## 场景标签

`目标检测` `语义搜索` `图像视频处理` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L7: OpenNVR is open-source video infrastructure for organisations and people who cannot hand their cameras to a vendor. 
> L114: |📼|**A complete NVR**|ONVIF and RTSP cameras in, recording and live view out, a detector always on. Works on day o
> L115: |🧠|**An AI platform for cameras**|Any model behind a REST or WebSocket endpoint becomes a capability through a pub

## 星数曲线

```mermaid
xychart-beta
    title "open-nvr/open-nvr 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 205 --> 247
    line [208, 209, 211, 214, 215, 218, 220, 222, 223, 226, 228, 230, 232, 235, 239, 240, 241, 243, 244, 243, 243]
```

2026-11-18 208 → 2026-12-17 243（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `4233c817d0a8` · [字段定义](../../DATASET.md)*
