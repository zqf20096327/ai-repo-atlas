# coleam00/Archon

⭐ 24,158 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/coleam00/Archon) · [官网](https://archon.diy) · 个人维护

**给 AI 编码流程构建可复用 YAML 工作流的运行引擎**

Archon 是一个开源的 AI 编码 harness 构建器：用户以 YAML 描述工作流（节点可为 agent 提示、bash 命令、脚本、循环、人工等待），引擎通过既有编码 agent 的 CLI/SDK（Claude Code、Codex、Pi）执行，自带 SDLC 工作流包实现从 issue 到合并 PR 的流程。内置队列、人工决策点（attention item）、事件日志与费用记录，数据存于本地 SQLite/PostgreSQL。MIT 许可，支持 macOS/Linux/Windows 安装脚本、Homebrew、源码与 Docker 部署，提供 CLI 与 Web 控制台，可接入 Slack 与 GitHub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 26,76 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 40,858(26 个 release)
- 平台:WINDOWS / MACOS / LINUX / WEB · 协议:MCP

## 能力要点

- YAML 图结构工作流引擎，支持 agent/脚本/循环/人工审批节点
- 以插件方式接入 Claude Code、Codex、Pi 等 agent 运行时
- 每次运行留存事件日志、转录与费用记录，SQLite/PostgreSQL 自托管
- 插件以 GitHub 为注册中心，archon plugin add 安装

## 适用场景

- 把团队编码流程固化为可复用的工作流
- 让 AI agent 在审批门控下从 issue 走到合并 PR
- 将内容生产、调研、运维等流程纳入同一工作流引擎

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L14: Archon is a factory builder. You describe how work should get done as YAML workflows, and Archon runs them with AI 
> L27: - **Your agents, your subscriptions.** Archon is not another coding agent. It runs Claude Code, Codex and Pi throug
> L82: |Provider|An agent runtime|Claude Code, Codex, Pi|

## 星数曲线

```mermaid
xychart-beta
    title "coleam00/Archon 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 23947 --> 24177
    line [23966, 23977, 23980, 23985, 24004, 24015, 24019, 24022, 24027, 24032, 24049, 24055, 24064, 24069, 24071, 24081, 24092, 24096, 24100, 24103, 24111, 24120, 24126, 24135, 24147, 24158]
```

2026-11-21 23,966 → 2026-12-20 24,158（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `43374e81b578` · [字段定义](../../DATASET.md)*
