# coleam00/Archon

⭐ 24,081 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/coleam00/Archon) · [官网](https://archon.diy) · 个人维护

**给 AI 编码流程构建 YAML 工作流的编排引擎**

Archon 是一个用于 AI 编码的工作流编排工具：用户以 YAML 描述流程，Archon 以节点图运行工作流，在需要的环节调用编码 agent（Claude Code、Codex、Pi，通过其各自 CLI/SDK）、脚本或人工决策节点。核心包含工作流引擎、隔离（git worktree）、持久状态、注意力队列与审计日志，数据存于本地 SQLite 或 PostgreSQL。内置 sdlc 包将 issue 一路推进到合并 PR；流程可扩展到内容生产、研究等非编码场景，插件通过 GitHub 仓库分发。本体是编排引擎而非编码 agent，自身不含模型。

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

- YAML 工作流图：agent 节点、脚本节点、循环与人工审批门
- 人工在环：不可决策处暂停为注意力项，含建议与选项
- 通过各 CLI/SDK 运行 Claude Code、Codex、Pi，使用用户已有账号
- 插件体系：workflow pack/provider/forge/chat 四类，GitHub 作注册表

## 适用场景

- 把修复 issue 到开 PR 的流程固化为可重复的工作流
- 多个运行并行处理同一仓库的任务（各自 git worktree）
- 把审批门与事件日志纳入团队编码治理
- 用同样的引擎编排非编码流程（内容生产、运营等）

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Archon is a factory builder. You describe how work should get done as YAML workflows, and Archon runs them with AI 
> L27: - **Your agents, your subscriptions.** Archon is not another coding agent. It runs Claude Code, Codex and Pi throug
> L82: |Provider|An agent runtime|Claude Code, Codex, Pi|

## 星数曲线

```mermaid
xychart-beta
    title "coleam00/Archon 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 23842 --> 24091
    line [23862, 23884, 23892, 23902, 23912, 23922, 23924, 23928, 23940, 23950, 23955, 23966, 23977, 23980, 23985, 24004, 24015, 24019, 24022, 24027, 24032, 24049, 24055, 24064, 24069, 24071, 24071]
```

2026-11-08 23,862 → 2026-12-08 24,071（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0dbb83a93807` · [字段定义](../../DATASET.md)*
