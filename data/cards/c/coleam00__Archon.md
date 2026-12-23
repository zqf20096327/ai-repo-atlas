# coleam00/Archon

⭐ 24,186 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/coleam00/Archon) · [官网](https://archon.diy) · 个人维护

**AI 编码工作流编排器：用 YAML 固化流程由 agent 执行**

Archon 是一个面向 AI 编码的工作流引擎（harness builder）：用户以 YAML 描述工作流（节点可为 agent 提示、bash 命令、脚本、循环、人工等待或子工作流），引擎驱动 Claude Code、Codex、Pi 等 coding agent 的 CLI/SDK 执行。内置 SDLC pack 覆盖从 issue 到合并 PR 的流程，含构建队列、合并队列、人工审批（attention item）、事件日志与运行成本记录。数据默认 SQLite，可选 PostgreSQL；自托管运行，支持插件（workflow pack/provider/forge/chat）与 GitHub 插件注册表。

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

- YAML 图状工作流：agent 节点、脚本节点、人工审批节点组合
- 运行 Claude Code/Codex/Pi 的自有 CLI 与 SDK，使用用户已有账号
- attention queue：运行到需要决策时暂停并给出建议与选项
- 插件体系（workflow/provider/forge/chat）以 GitHub 为注册表

## 适用场景

- 把 issue 到 PR 的流程固化为可复现的自动化工厂
- 多个运行并行处理同一仓库（git worktree 隔离）
- 通过 Slack 或 GitHub webhook 启动和跟进运行
- 将内容生产、运维等非编码流程写成工作流执行

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L14: Archon is a factory builder. You describe how work should get done as YAML workflows, and Archon runs them with AI 
> L27: - **Your agents, your subscriptions.** Archon is not another coding agent. It runs Claude Code, Codex and Pi throug

## 星数曲线

```mermaid
xychart-beta
    title "coleam00/Archon 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23960 --> 24206
    line [23980, 23985, 24004, 24015, 24019, 24022, 24027, 24032, 24049, 24055, 24064, 24069, 24071, 24081, 24092, 24096, 24100, 24103, 24111, 24120, 24126, 24135, 24147, 24158, 24164, 24175, 24186]
```

2026-11-24 23,980 → 2026-12-23 24,186（+206）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bd6eaf99d824` · [字段定义](../../DATASET.md)*
