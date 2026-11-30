# 4paradigm/phanthymotus

⭐ 61 · Python · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/4paradigm/phanthymotus) · [官网](https://motus.phanthy.com/) · 组织维护 · 中文 README

**给具身 AI 智能体提供感知-决策-执行框架的平台**

基于 ROS2 的开源具身智能框架，通过驱动以 MCP 服务器形式接入传感器与执行器，运行事件驱动的 sense→think→act Agent 循环，集成 ASR/TTS/VLM 感知模块与 VLA/导航/抓取执行模型。提供 Web 仪表盘进行可视化编排与设备监控，支持多机器人对等协作（mDNS/BLE/云端发现、mTLS 配对）。经一条安装脚本部署，自动安装 Docker 并启动服务；ActuCore 目前不内置执行模型卡片，需按机器人选型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web 画布拖拽编排设备、传感器与 AI 模型
- 事件驱动的 LLM Agent 循环，支持多轮工具调用与中断
- 统一 MCP 数据总线，每设备一个 MCP 服务器
- 多机器人对等协作：mDNS/BLE/云端发现与 Ed25519 配对

## 适用场景

- 为机器人硬件接入传感器与执行模型并编排成感知-决策-执行回路
- 在 Jetson 等设备上本地运行 ASR/TTS 与视觉理解
- 多台机器人组网协作并共享状态

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Give Embodied AI a Real Soul.** PhanthyMotus is a next-generation, open-source framework and platform for Embodied
> L41: - **ROS2 Integration** — Native DDS bridge for seamless ROS2 topic relay and monitoring
> L58: - **ModelHub (ports 15740 / 15741)** — On-robot serving for the large models the loop itself thinks with, maintaine

## 星数曲线

```mermaid
xychart-beta
    title "4paradigm/phanthymotus 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30"]
    y-axis "stars" 46 --> 62
    line [48, 49, 47, 54, 55, 56, 57, 59, 60, 61, 61]
```

2026-10-28 48 → 2026-11-30 61（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e81d3285a906` · [字段定义](../../DATASET.md)*
