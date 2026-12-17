# coleam00/Archon

⭐ 24,126 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/coleam00/Archon) · [官网](https://archon.diy) · 个人维护

**AI 编码工作流编排器：用 YAML 定义流程并驱动编码 Agent 执行**

以 YAML 工作流描述软件开发流程，由引擎调度 AI Agent、脚本与人工决策节点执行，目标是让编码过程可重复。核心为工作流引擎、隔离（git worktree）、持久状态、注意力队列与审计日志；通过插件接入 Agent 运行时（Claude Code、Codex、Pi）、代码托管（GitHub）与聊天（Slack）。内置 sdlc 包覆盖从 issue 到合并 PR 的流程。自托管，默认 SQLite，可选 PostgreSQL；MIT 许可，macOS/Linux/Windows 提供安装脚本、Homebrew，另有源码与 Docker 方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 26,76 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 40,858(26 个 release)
- 平台:WINDOWS / MACOS / LINUX / WEB · 协议:MCP

## 能力要点

- YAML 工作流引擎：agent、脚本、循环、审批门等节点组成流程图
- 运行各自使用独立 git worktree，可并行多个运行
- 插件体系：工作流包、Agent 运行时、代码托管、聊天平台四类
- 内置 sdlc 包：issue 分诊、构建队列、合并队列与发现归档

## 适用场景

- 把修 bug、开 PR 的固定流程写成工作流交给编码 Agent 执行
- 在审批门处人工决策，其余步骤由队列自动推进
- 通过 Slack 或 GitHub webhook 远程启动和跟进运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Archon is a factory builder. You describe how work should get done as YAML workflows, and Archon runs them with AI 
> L27: - **Your agents, your subscriptions.** Archon is not another coding agent. It runs Claude Code, Codex and Pi throug
> L82: |Provider|An agent runtime|Claude Code, Codex, Pi|

## 星数曲线

```mermaid
xychart-beta
    title "coleam00/Archon 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 23922 --> 24144
    line [23940, 23950, 23955, 23966, 23977, 23980, 23985, 24004, 24015, 24019, 24022, 24027, 24032, 24049, 24055, 24064, 24069, 24071, 24081, 24092, 24096, 24100, 24103, 24111, 24120, 24126]
```

2026-11-18 23,940 → 2026-12-17 24,126（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7399d7831d1d` · [字段定义](../../DATASET.md)*
