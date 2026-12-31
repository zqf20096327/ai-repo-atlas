# coleam00/Archon

⭐ 24,240 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/coleam00/Archon) · [官网](https://archon.diy) · 个人维护

**AI 编码工作流编排引擎：把流程固化为 YAML 工作流**

开源的 AI 编码 harness 构建工具：用户以 YAML 描述工作流图（agent 节点、脚本、循环、审批等待），引擎负责执行、隔离（每个 run 独立 git worktree）、持久状态、attention 队列与事件审计，数据库默认 SQLite，可选 PostgreSQL。它自身不是编码 agent，而是通过各 agent 的 CLI/SDK 运行 Claude Code、Codex 和 Pi，使用用户已有的账号。支持自托管安装（脚本/brew/源码/Docker）、插件体系（工作流包/Provider/Forge/Chat）与 web 控制台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 26,76 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 40,858(26 个 release)
- 平台:WINDOWS / MACOS / LINUX / WEB · 协议:MCP

## 能力要点

- YAML 工作流图：agent/脚本/循环/审批节点组合编排
- 通过各 agent 自身 CLI/SDK 运行 Claude Code、Codex 和 Pi
- attention 队列机制：run 遇决策点暂停等待用户处理
- 插件体系以 GitHub 为注册表，archon plugin add 安装

## 适用场景

- 把 issue 到合并 PR 的编码流程固化成可重复的工作流
- 让多个 run 并行处理同一仓库的不同任务
- 在 Slack/GitHub 上启动并跟进自动化运行

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L27: - **Your agents, your subscriptions.** Archon is not another coding agent. It runs Claude Code, Codex and Pi throug
> L80: |Provider|An agent runtime|Claude Code, Codex, Pi|

## 星数曲线

```mermaid
xychart-beta
    title "coleam00/Archon 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 24012 --> 24260
    line [24032, 24049, 24055, 24064, 24069, 24071, 24081, 24092, 24096, 24100, 24103, 24111, 24120, 24126, 24135, 24147, 24158, 24164, 24175, 24186, 24189, 24193, 24208, 24211, 24221, 24235, 24240]
```

2026-12-02 24,032 → 2026-12-31 24,240（+208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1a1d14603557` · [字段定义](../../DATASET.md)*
