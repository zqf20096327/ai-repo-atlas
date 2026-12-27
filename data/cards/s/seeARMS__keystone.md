# seeARMS/keystone

⭐ 1,742 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/seeARMS/keystone) · [官网](https://keystone.armstr.ng) · 个人维护

**为 UniFi Protect 提供虚拟 AI Key/AI Port 的本地模型软件**

以软件形式替代 Ubiquiti AI Key/AI Port 硬件，接入 UniFi Protect 后提供自然语言与照片搜索、事件描述生成、人脸与车牌识别、第三方 ONVIF 摄像头智能检测、语音转写等功能。搜索默认在 CPU 本地运行；事件描述需要视觉模型（Ollama 或 API）。支持 Home Assistant OS、Docker Compose、Proxmox、Debian/Ubuntu、Unraid、macOS 多种安装方式，Apache 2.0 许可，声明与 Ubiquiti 无隶属关系。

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

- 以虚拟设备形式被 UniFi Protect 采用，无需修改数据库或固件
- 本地自然语言与照片搜索，默认 CPU 运行无需额外配置
- 第三方 ONVIF 摄像头（Reolink/Amcrest/Scrypted Nest）最多 10 路 HD 智能检测
- 可选 webhooks 与 MQTT 集成 Home Assistant 或 ntfy

## 适用场景

- 在不购买 AI Key/AI Port 的情况下为 UniFi Protect 开启 AI 功能
- 让 Reolink 等第三方摄像头接入 Protect 的智能检测
- 本地人脸与车牌识别并归入 Faces/Known Vehicles
- 把摄像头事件描述推送至 Home Assistant 自动化

## 场景标签

`语义搜索` `人脸识别` `语音识别` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L12: UniFi Protect's best AI features — plain-English search, detailed event descriptions, face and license plate recogn
> L26: - **Plain-English & photo search (Find Anything)** — *on by default*
> L29: - **Event descriptions** — *needs a vision model (Ollama or API)*

## 星数曲线

```mermaid
xychart-beta
    title "seeARMS/keystone 星数(近 21 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 448 --> 1859
    line [565, 1066, 1187, 1333, 1425, 1456, 1473, 1483, 1521, 1551, 1566, 1584, 1597, 1613, 1622, 1637, 1643, 1657, 1716, 1731, 1742]
```

2026-12-05 565 → 2026-12-27 1,742（+1,177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7890aab3a5a1` · [字段定义](../../DATASET.md)*
