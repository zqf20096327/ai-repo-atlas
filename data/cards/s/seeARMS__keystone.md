# seeARMS/keystone

⭐ 1,066 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/seeARMS/keystone) · [官网](https://keystone.armstr.ng) · 个人维护

**自托管虚拟 AI Key，为 UniFi Protect 提供本地 AI 功能**

以软件形式模拟 Ubiquiti 的 AI Key/AI Port 硬件，接入 UniFi Protect 后提供自然语言与图片搜索、事件描述、人脸与车牌识别、第三方 ONVIF 摄像头智能检测、语音转录等能力，全部在本地运行，无需云订阅。提供 Home Assistant OS 应用、Docker Compose、Proxmox LXC 与 Debian/Ubuntu 安装脚本多种部署方式；搜索默认可在 CPU 上运行，事件描述需另行配置 Ollama 或 API 视觉端点。声明为非官方社区项目，未经 Ubiquiti 认可。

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

- 在 Protect 原生搜索栏中支持自然语言与参考照片检索，可在 CPU 上本地运行
- 将摄像头事件生成具体文字描述，并映射到 Protect 内置标签与自动化
- 虚拟 AI Port 可为最多 10 路 ONVIF 第三方摄像头提供人/车/动物/包裹等智能检测
- 支持人脸识别、车牌识别与 9 种音频事件的本地转录

## 适用场景

- 在自有硬件上获得 UniFi Protect 的语义搜索与事件描述功能
- 让 Reolink/Amcrest 等第三方摄像头接入 Protect 的智能检测
- 通过 webhook/MQTT 将事件描述发送到 Home Assistant
- 本地识别人脸与车牌并归类到 Protect 的 Faces/Known Vehicles

## 场景标签

`语义搜索` `人脸识别` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L3: **A free, virtual AI Key and AI Port for UniFi Protect.**
> L12: UniFi Protect's best AI features — plain-English search, detailed event descriptions, face and license plate recogn
> L26: - **Plain-English & photo search (Find Anything)** — *on by default*

## 星数曲线

```mermaid
xychart-beta
    title "seeARMS/keystone 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 515 --> 1116
    line [565, 1066]
```

2026-12-05 565 → 2026-12-06 1,066（+501）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ae95e2bdd548` · [字段定义](../../DATASET.md)*
