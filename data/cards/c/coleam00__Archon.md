# coleam00/Archon

⭐ 24,235 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/coleam00/Archon) · [官网](https://archon.diy) · 组织维护

**为 AI 编码构建可复现 YAML 工作流的 harness 构建器**

以 YAML 描述工作流，由引擎调度 AI agent、脚本与人工决策节点执行；软件工厂包从 issue 走到合并 PR。核心包含工作流引擎、git worktree 隔离、持久化状态、审批队列与审计日志，数据默认存 SQLite，可选 PostgreSQL。通过插件契约接入 agent 运行时（Claude Code/Codex/Pi）、代码托管与聊天平台，插件以 GitHub 为注册表用 `archon plugin add` 安装。提供 CLI 与 Web 控制台，自托管运行。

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

- YAML 工作流图：agent、bash、脚本、循环、人工审批等节点类型
- 每次运行独立的 git worktree 隔离与完整事件日志
- 插件体系：workflow pack / provider / forge / chat 四类，GitHub 为注册表
- 运行到需人决策时暂停为 attention item，附推荐与选项

## 适用场景

- 把 issue 到 PR 的流程固化为可重复执行的工作流
- 多个自动化运行并行处理同一仓库的不同任务
- 为内容生产、研究、运维等非编码流程编排 agent 与脚本步骤

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Archon is a factory builder. You describe how work should get done as YAML workflows, and Archon runs them with AI 
> L27: - **Your agents, your subscriptions.** Archon is not another coding agent. It runs Claude Code, Codex and Pi throug
> L80: |Provider|An agent runtime|Claude Code, Codex, Pi|

## 星数曲线

```mermaid
xychart-beta
    title "coleam00/Archon 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 24007 --> 24255
    line [24027, 24032, 24049, 24055, 24064, 24069, 24071, 24081, 24092, 24096, 24100, 24103, 24111, 24120, 24126, 24135, 24147, 24158, 24164, 24175, 24186, 24189, 24193, 24208, 24211, 24221, 24235]
```

2026-12-01 24,027 → 2026-12-30 24,235（+208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `43272d3256a3` · [字段定义](../../DATASET.md)*
