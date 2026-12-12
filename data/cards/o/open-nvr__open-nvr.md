# open-nvr/open-nvr

⭐ 241 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/open-nvr/open-nvr) · [官网](https://opennvr.org) · 组织维护

**自托管视频 AI 平台：在自有硬件上为摄像头接入任意 AI 模型**

OpenNVR 是面向无法将摄像头交给厂商的组织的开源视频基础设施，包含三部分：完整的 NVR（ONVIF/RTSP 接入、录制、实时查看）、AI 平台（通过统一契约将任意模型接入摄像头，经 REST/WebSocket 端点注册为能力）、以及两个 Apache-2.0 SDK 供编写应用与模型适配器。内置 14 个可安装应用（入侵、徘徊、车牌、门铃、对话 agent 等），支持离线部署、模型指纹审计、双 NIC 暗网摄像头隔离。以 Docker 两命令启动，AGPL v3 许可。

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

- 统一模型契约：任意模型经 REST/WebSocket 端点注册为可热交换的适配器，权重 SHA-256 指纹审计
- 14 个预置应用：入侵/徘徊/占位/越线/车牌/门铃/警卫扫描/X 光屏读/可对话 camera agent 等
- 分级检测：Tier-0 低帧率常驻检测按需唤醒重型模型
- 双默认拒绝网关（offline 模式与 local_only AI 主权策略）与出口代理白名单

## 适用场景

- 在无法外联的隔离站点部署摄像头 AI 分析
- 把现有 ONVIF/RTSP 摄像头改造成可安装应用的智能 NVR
- 通过 ROS 2 让机器人读取摄像头识别结果
- 用两个 SDK 为自有模型编写适配器并私有部署

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: OpenNVR is open-source video infrastructure for organisations and people who cannot hand their cameras to a vendor. 
> L115: |🧠|**An AI platform for cameras**|Any model behind a REST or WebSocket endpoint becomes a capability through a pub
> L116: |🛠️|**A product you build on**|Two Apache-2.0 SDKs on PyPI. Write a server-side application or an adapter for your

## 星数曲线

```mermaid
xychart-beta
    title "open-nvr/open-nvr 星数(近 19 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 201 --> 243
    line [204, 205, 206, 208, 209, 211, 214, 215, 218, 220, 222, 223, 226, 228, 230, 232, 235, 239, 240]
```

2026-11-13 204 → 2026-12-12 240（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `82474aa6a63c` · [字段定义](../../DATASET.md)*
