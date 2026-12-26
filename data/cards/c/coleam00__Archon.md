# coleam00/Archon

⭐ 24,208 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/coleam00/Archon) · [官网](https://archon.diy) · 个人维护

**用 YAML 工作流编排 AI 编码代理的开源 harness 构建器**

Archon 让用户把工作过程写成 YAML 工作流（节点可为 agent 提示、bash 命令、脚本、循环、人工决策或子工作流），由引擎运行并产生固定步骤、检查与审批门。核心包含工作流引擎、隔离（git worktree）、持久状态、注意力队列与审计日志，数据默认存 SQLite，可选 PostgreSQL。它不自带编码代理，而是通过各自的 CLI/SDK 运行 Claude Code、Codex 与 Pi，支持插件（workflow pack/provider/forge/chat）经 GitHub 分发；内置 sdlc 包覆盖从 issue 到合并 PR 的流程，提供 CLI 安装脚本、Homebrew、源码与 Docker 安装方式。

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

- YAML 工作流图：agent、脚本、循环与人工审批节点混合编排
- 通过各代理自身 CLI/SDK 运行 Claude Code、Codex、Pi，沿用用户已有账号
- 注意力队列：运行仅在需要人决策时暂停并给出建议与选项
- 插件体系（workflow pack/provider/forge/chat）以 GitHub 为注册中心

## 适用场景

- 把 issue 到合并 PR 的团队流程固化为可重复的工作流
- 为内容生产、研究、运维等非编码流程编写多步骤工作流
- 用注意力队列让人只在关键决策点介入自动化流程

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Archon is a factory builder. You describe how work should get done as YAML workflows, and Archon runs them with AI 
> L27: - **Your agents, your subscriptions.** Archon is not another coding agent. It runs Claude Code, Codex and Pi throug
> L82: |Provider|An agent runtime|Claude Code, Codex, Pi|

## 星数曲线

```mermaid
xychart-beta
    title "coleam00/Archon 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23996 --> 24227
    line [24015, 24019, 24022, 24027, 24032, 24049, 24055, 24064, 24069, 24071, 24081, 24092, 24096, 24100, 24103, 24111, 24120, 24126, 24135, 24147, 24158, 24164, 24175, 24186, 24189, 24193, 24208]
```

2026-11-27 24,015 → 2026-12-26 24,208（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `11d6dde9a34d` · [字段定义](../../DATASET.md)*
