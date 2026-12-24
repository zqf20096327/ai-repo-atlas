# razzant/ouroboros

⭐ 1,842 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/razzant/ouroboros) · [官网](https://ouroboros-agent.ai/) · 个人维护

**跨任务延续身份与记忆的通用桌面 AI agent，可自我改写**

通用 AI agent，身份、持久记忆与历史跨任务和重启延续；可在外部项目上工作、协调专家 agent 集群，并能改写自身运行的代码、架构、提示词与工具（须经独立 agent 审查的演化流程）。以原生桌面应用或无头 CLI 运行，仓库、记忆与历史留在本地；推理可配置远程 API 或本地 GGUF 模型。默认不发送遥测，内置支出限额（总 $200、单任务 $50）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 身份与持久记忆跨任务与重启延续
- 支持自我改写代码、架构与提示词，经独立 agent 审查
- 桌面应用与 headless CLI 双形态，支持本地 GGUF 模型推理
- 默认无遥测，内置三级支出限额

## 适用场景

- 在本地管理长期持续的多 agent 编码任务
- 让 agent 维护和演化自己的运行实现
- 离线/本地模型环境下运行通用 agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: Ouroboros is an open-source, general-purpose AI agent whose identity, durable memory, and history continue across t
> L20: It runs as a native desktop app or through a headless CLI. The runtime keeps its repository, durable memory, histor
> L85: To run tasks, choose a connected Codex account as the Main model source, configure a supported remote provider API 

## 星数曲线

```mermaid
xychart-beta
    title "razzant/ouroboros 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1690 --> 1851
    line [1703, 1707, 1717, 1727, 1736, 1738, 1739, 1743, 1756, 1760, 1759, 1765, 1772, 1785, 1789, 1790, 1792, 1793, 1809, 1816, 1820, 1823, 1824, 1828, 1833, 1836, 1838]
```

2026-11-25 1,703 → 2026-12-24 1,838（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c7cf608af096` · [字段定义](../../DATASET.md)*
