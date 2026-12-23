# Kohaku-Lab/KohakuTerrarium

⭐ 566 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Kohaku-Lab/KohakuTerrarium) · [官网](https://terrarium.kohaku-lab.org/) · 组织维护 · 中文 README

**构建与运行 agent 及多 agent 团队的 Python 框架与应用**

面向需要定制 agent 形态的开发者：框架把控制器循环、工具分发、触发器、子 agent、会话持久化等底层机制统一封装，新 agent 形态通过配置文件加少量自定义模块实现。核心抽象为 creature（六模块独立 agent），由 Terrarium 引擎托管，支持多 agent 图组合、MCP 接入、包市场与管道运算符。提供 CLI、TUI、web 仪表盘与桌面应用，默认鉴权关闭。不适用需要低于 50ms 单次延迟的场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- creature 六模块模型：controller/input/output/tools/triggers/sub-agents
- 会话持久化与恢复，kt resume 与 SessionReader 离线回放
- MCP 支持（stdio/streamable-HTTP）与四个元工具控制提示体积
- CLI、TUI、web 仪表盘、原生桌面应用多运行时界面

## 适用场景

- 用 Python 把 agent 嵌入自己的批处理、机器人或流水线
- 组合多个 agent 成团队协作完成任务
- 基于官方 kt-biome 包定制自己的编码 agent

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L45: KohakuTerrarium is a framework for building agents, not another agent.
> L51: The core abstraction is the **creature**: a standalone agent with its own controller, tools, sub-agents, triggers, 
> L90: - **Multiple runtime surfaces.** CLI, TUI, web dashboard, and native desktop app out of the box.

## 星数曲线

```mermaid
xychart-beta
    title "Kohaku-Lab/KohakuTerrarium 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 554 --> 567
    line [555, 556, 557, 558, 559, 560, 561, 562, 563, 565, 566, 566]
```

2026-11-24 555 → 2026-12-23 566（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `557b5a85f90d` · [字段定义](../../DATASET.md)*
