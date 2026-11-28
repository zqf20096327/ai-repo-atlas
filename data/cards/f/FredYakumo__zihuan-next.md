# FredYakumo/zihuan-next

⭐ 103 · Rust · AGPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/FredYakumo/zihuan-next) · 个人维护 · 中文 README

**Rust 编写的 AI Agent 平台：提供写码 Agent 与 QQ 机器人 Agent**

以 Rust 实现的 AI Agent 平台，内置两类基础 Agent：Workspace Agent（zihuan code，用于写代码）与即时通讯 Agent（QQ 机器人等），并支持为其开发自定义工具。模型推理可配置，支持 Candle、llama.cpp 及多种格式的在线 API。Agent 具备长期记忆与偏好机制，会记录与其交互的对象。分发形式为下载解压运行，提供 CPU 版与 NVIDIA CUDA 12.6 版本；zihuan_composer 可辅助安装本体及 Redis、数据库等依赖组件。许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Workspace Agent 与 IM Agent（QQ 机器人）两类基础 Agent
- 推理后端可切换：Candle、llama.cpp 或多种格式在线 API
- 支持为 Agent 开发自定义能力工具
- Agent 具备长期记忆与偏好好恶机制

## 适用场景

- 部署一个有长期记忆的 QQ 机器人
- 用 Workspace Agent 辅助写代码
- 自定义工具扩展 Agent 能力

## 场景标签

`Agent 记忆` `编码 Agent` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L11: Zihuan is a high-performance, highly customizable Rust-based AI Agent platform. Zihuan Impls a **interesting** **Wo
> L12: And Zihuan can easily tweak agent behavior and model inference details—whether using **Candle**, **llama.cpp**, or 
> L14: 紫幻是一个高性能和高可定制化的Rust的AI Agent平台，现在紫幻实现了一套我觉得比较有趣的**Workspace Agent(zihuan code，写代码的)**和**即时通讯软件Agent(QQ机器人啥的)** ~~*(

## 星数曲线

```mermaid
xychart-beta
    title "FredYakumo/zihuan-next 星数(近 11 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28"]
    y-axis "stars" 31 --> 109
    line [37, 38, 39, 37, 40, 41, 89, 99, 101, 103, 103]
```

2026-10-26 37 → 2026-11-28 103（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5326730094e2` · [字段定义](../../DATASET.md)*
