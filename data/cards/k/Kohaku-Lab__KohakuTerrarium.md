# Kohaku-Lab/KohakuTerrarium

⭐ 572 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Kohaku-Lab/KohakuTerrarium) · [官网](https://terrarium.kohaku-lab.org/) · 组织维护 · 中文 README

**构建与组合多 agent 团队的 Python 框架与应用**

面向需要构建、运行和组合 agent 及多 agent 团队的开发者，提供 creature 抽象（controller/tools/triggers/sub-agents/记忆/I/O 六模块）、Terrarium 图运行时、会话持久化与可搜索历史、MCP 接入、包系统与组合运算符。安装器自带 Python，无需预装；提供 CLI、TUI、web dashboard 与原生桌面多种运行面；支持 Docker、systemd、反向代理与多机 Laboratory 部署。README 提示不适合 sub-50ms 延迟场景及已有 agent 产品已满足稳定需求的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- creature 六模块 agent 抽象与多 agent 图编排（Terrarium 运行时）
- 会话持久化、resume 与可搜索历史（kt search）
- MCP 服务器接入与包系统/marketplace（kt install）
- CLI/TUI/web/桌面多运行面及四层可选认证

## 适用场景

- 用配置文件快速定制新的 agent 形态而不重写底层
- 从自己的 Python 代码驱动 agent 做批处理任务、机器人、流水线
- 组合多个 agent 成团队并跨机器分布式部署
- 管理 agent 的历史会话并离线回放分析

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L51: KohakuTerrarium is a framework for building agents, not another agent.
> L57: The core abstraction is the **creature**: a standalone agent with its own controller, tools, sub-agents, triggers, 
> L68: |**Agent**|***kt-biome***, Claude Code, Codex, OpenCode, OpenClaw, Hermes Agent…|***KohakuTerrarium***, smolagents|

## 星数曲线

```mermaid
xychart-beta
    title "Kohaku-Lab/KohakuTerrarium 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 555 --> 573
    line [556, 557, 558, 559, 560, 561, 562, 563, 565, 566, 567, 568, 572]
```

2026-11-27 556 → 2026-12-26 572（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `adb54876d939` · [字段定义](../../DATASET.md)*
