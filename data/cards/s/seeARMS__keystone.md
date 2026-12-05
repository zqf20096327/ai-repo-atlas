# seeARMS/keystone

⭐ 565 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/seeARMS/keystone) · [官网](https://keystone.armstr.ng) · 个人维护

**UniFi Protect 的免费虚拟 AI Key：本地模型提供搜索与识别**

作为软件形态的虚拟 AI Key（可选 AI Port）被 UniFi Protect 直接采用，替代 Ubiquiti 付费硬件。基于本地开放模型提供自然语言/照片搜索（Find Anything）、事件描述生成、人脸与车牌识别、第三方 ONVIF 摄像头的智能检测、语音转写，并映射到 Protect 原生标签与 Home Assistant/MQTT webhook。支持 Home Assistant OS、Docker Compose、Proxmox LXC 与 Debian/Ubuntu 安装；事件描述需外部视觉模型（Ollama 或 API）。声明为非官方社区项目，不含厂商固件或模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Protect 原生搜索栏做自然语言与照片搜索，CPU 本地运行
- 生成事件描述、人脸/车牌识别、9 种智能音频警报检测
- 第三方 ONVIF 摄像头通过虚拟 AI Port 获得原生智能检测
- 部署覆盖 Home Assistant OS、Docker Compose、Proxmox LXC、Debian/Ubuntu

## 适用场景

- 不给 Ubiquiti AI Key 付费，在自有设备上启用 Protect AI 功能
- 让 Reolink/Amcrest 等 ONVIF 摄像头接入 Protect 智能检测
- 把摄像头事件描述推送到 Home Assistant 做自动化
- 在本地网络内搜索人脸、车牌、车辆等录像事件

## 场景标签

`语音识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L12: UniFi Protect's best AI features — plain-English search, detailed event descriptions, face and license plate recogn
> L26: - **Plain-English & photo search (Find Anything)** — *on by default*
> L29: - **Event descriptions** — *needs a vision model (Ollama or API)*


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1578f3d3bab1` · [字段定义](../../DATASET.md)*
