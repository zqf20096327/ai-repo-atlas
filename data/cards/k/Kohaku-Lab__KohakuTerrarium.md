# Kohaku-Lab/KohakuTerrarium

⭐ 567 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Kohaku-Lab/KohakuTerrarium) · [官网](https://terrarium.kohaku-lab.org/) · 组织维护 · 中文 README

**AI agent 构建框架：内置运行时与工具，组装单/多 agent**

Python 编写的通用 agent 框架，核心抽象是 creature（自带控制器、工具、子 agent、触发器、记忆的独立 agent），由 Terrarium 图运行时托管，上层 Studio 负责目录、会话持久化与 Web/桌面/API 管理界面，可选 Laboratory 层跨机部署。提供 CLI、TUI、Web 仪表盘与桌面应用多种运行面，附带 Python API、包系统与市场、MCP 接入、会话检索与后台上下文压缩。安装器自带 Python，亦支持 pip 与源码安装；官方 agent 包为 kt-biome。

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

- creature 六模块模型：控制器/输入/输出/工具/触发器/子 agent
- 内置会话持久化、恢复与可搜索的历史索引
- MCP 支持（stdio / streamable-HTTP）与包系统及市场
- CLI、TUI、Web 仪表盘、桌面应用多运行面，支持 Docker/systemd 部署

## 适用场景

- 快速定制新形态的 agent 而不重写底层运行时
- 从自己的 Python 代码驱动 agent 做批处理任务、机器人、流水线
- 组合多 agent 团队并管理会话与拓扑
- 部署 Web 仪表盘或桌面端管理 agent 会话

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L51: KohakuTerrarium is a framework for building agents, not another agent.
> L57: The core abstraction is the **creature**: a standalone agent with its own controller, tools, sub-agents, triggers, 
> L68: |**Agent**|***kt-biome***, Claude Code, Codex, OpenCode, OpenClaw, Hermes Agent…|***KohakuTerrarium***, smolagents|

## 星数曲线

```mermaid
xychart-beta
    title "Kohaku-Lab/KohakuTerrarium 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 554 --> 568
    line [555, 556, 557, 558, 559, 560, 561, 562, 563, 565, 566, 567]
```

2026-11-25 555 → 2026-12-24 567（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b9c72146b23c` · [字段定义](../../DATASET.md)*
