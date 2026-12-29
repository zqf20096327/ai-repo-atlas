# miniLV/coding-agent-memory

⭐ 13 · JavaScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/miniLV/coding-agent-memory) · 个人维护 · 中文 README

**为 Codex/Claude Code 用户提供本机工程会话的 Markdown 记忆库**

把 Codex / Claude Code 的本机会话编译成可查询、可审计的 Markdown Wiki，通过 engineering-memory-loader 在新任务中找回历史结论、命令与失败原因。机制上采用有界 Evidence Snapshot、Daily/Weekly 记忆循环、Reconcile 晋升/纠错/退休流程和两级记忆（Daily Wiki 与 Concept），带 secret lint 与信任边界约束。数据纯本地，不依赖向量数据库或托管服务；定时执行当前只支持 Codex App Automations，其他 runner 在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本机会话编译为可 Git 管理的 Markdown Wiki，无需向量数据库
- 两级记忆：Daily Wiki 保留证据，Reconcile 将复核过的主题沉淀为带 status 的 Concept
- Evidence Snapshot 记录读取/跳过账目，verify 拒绝算不平的数据
- 内置合成 fixture 的可复现测试与严格 Wiki lint

## 适用场景

- 在新任务中召回以前调查过的结论、命令和踩坑经验
- 以可审计方式沉淀团队工程决策，纳入 Git 管理
- 在业务 repo 中按 key（如 issue id）检索相关历史会话

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  让 Codex / Claude Code 记住你做过的工程工作。
> L21: AI 编程助手每次开启新任务，都可能重复调查你已经解决过的问题。这个项目把 Codex / Claude Code 的本机会话整理成一个 Markdown Wiki，再通过 `engineering-memory-loader` 
> L50: 整体架构：本机会话先生成一份有界 Evidence Snapshot，再编译成 Daily Wiki；Reconcile 负责晋升、纠错、标冲突和退休，最终通过 memory loader 回到下一次任务。

## 星数曲线

```mermaid
xychart-beta
    title "miniLV/coding-agent-memory 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `13a26dec476f` · [字段定义](../../DATASET.md)*
