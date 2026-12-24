# open-nvr/open-nvr

⭐ 306 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/open-nvr/open-nvr) · [官网](https://opennvr.org) · 组织维护

**自托管视觉 AI 平台：为已有摄像头提供录像与 AI 检测应用**

开源自托管视频基础设施：像 NVR 一样录像与直播，同时通过统一适配器契约接入任意 AI 模型，在自有硬件上运行目标检测、车牌识别、PPE、入侵检测、自然语言搜索与可对话的摄像头 agent，并提供 14 个可安装应用。通过 MQTT discovery 与 Home Assistant 集成，支持 ROS 2 供机器人读取视觉结果。运行需 Docker，两条命令启动；支持离线/气隙部署，默认拒绝云端路由，模型权重以 SHA-256 指纹审计。许可证为 AGPL v3，两个 SDK 为 Apache-2.0。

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

- 任意 ONVIF/RTSP 摄像头接入，录像与检测开箱即用
- 统一适配器契约可热插拔任意模型，权重指纹审计
- 两个 Apache-2.0 SDK（app/adapter）发布于 PyPI
- 支持气隙部署与双网卡摄像头网络隔离

## 适用场景

- 在自有硬件上为园区/机构摄像头添加检测与告警
- 气隙环境下运行本地视觉 AI 并保留审计日志
- 通过 Home Assistant 管理摄像头设备与区域
- 为机器人通过 ROS 2 提供视觉感知

## 场景标签

`目标检测` `语义搜索` `图像视频处理` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L7: OpenNVR is open-source video infrastructure for organisations and people who cannot hand their cameras to a vendor. 
> L115: |🧠|**An AI platform for cameras**|Any model behind a REST or WebSocket endpoint becomes a capability through a pub

## 星数曲线

```mermaid
xychart-beta
    title "open-nvr/open-nvr 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 206 --> 315
    line [215, 218, 220, 222, 223, 226, 228, 230, 232, 235, 239, 240, 241, 243, 244, 243, 252, 291, 296, 298, 300, 303, 306]
```

2026-11-25 215 → 2026-12-24 306（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e91686e3c608` · [字段定义](../../DATASET.md)*
