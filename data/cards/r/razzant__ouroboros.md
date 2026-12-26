# razzant/ouroboros

⭐ 1,844 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/razzant/ouroboros) · [官网](https://ouroboros-agent.ai/) · 组织维护 · 中文 README

**跨任务持续记忆的开源通用 AI 桌面智能体**

Ouroboros 是开源通用 AI agent，其身份、持久记忆与历史跨任务和重启延续。可处理外部项目、协调专业 agent 集群，并可重写自身运行所依赖的代码、架构、提示词、工具与依赖（经 CONTRIBUTING.md 定义的审查流程）。以原生桌面应用或无头 CLI 运行，仓库、记忆与界面保留在本机，推理可用配置的远程 API 或本地 GGUF 模型。默认不发送遥测；内置 $200/$50/$15 分层的支出限额。桌面安装包捆绑 CPython 与 SQLite，覆盖 macOS/Windows/Linux 多种格式。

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

- 身份与持久记忆跨任务和重启延续，可经审查流程重写自身代码与工具
- 桌面应用与无头 CLI 两种形态，支持远程 API 或本地 GGUF 推理
- 默认无遥测，数据与历史保留本机
- macOS/Windows/Linux 安装包与 Homebrew cask，内置 CLI 安装器

## 适用场景

- 让 agent 长期承接外部项目的编码与审查任务
- 在本机运行具备持久记忆的多 agent 协作
- 需要本地 GGUF 推理、数据不出本机的 agent 部署

## 场景标签

`AI 助手` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: Ouroboros is an open-source, general-purpose AI agent whose identity, durable memory, and history continue across t
> L20: It runs as a native desktop app or through a headless CLI. The runtime keeps its repository, durable memory, histor
> L87: To run tasks, choose a connected Codex account as the Main model source, configure a supported remote provider API 

## 星数曲线

```mermaid
xychart-beta
    title "razzant/ouroboros 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1705 --> 1856
    line [1717, 1727, 1736, 1738, 1739, 1743, 1756, 1760, 1759, 1765, 1772, 1785, 1789, 1790, 1792, 1793, 1809, 1816, 1820, 1823, 1824, 1828, 1833, 1836, 1838, 1842, 1844]
```

2026-11-27 1,717 → 2026-12-26 1,844（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `ee32d73ab179` · [字段定义](../../DATASET.md)*
