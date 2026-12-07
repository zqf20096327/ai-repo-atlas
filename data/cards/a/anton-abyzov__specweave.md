# anton-abyzov/specweave

⭐ 180 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/anton-abyzov/specweave) · [官网](https://spec-weave.com) · 个人维护

**规范驱动的开发 CLI：spec/任务/证据存于 git，供多 AI 编码代理接力**

一个以规范（spec）为核心的 CLI 工具：每个功能增量以 spec.md 声明问题、范围、验收标准，任务领取与完成通过 ledger.jsonl 追加记录，测试证据未通过则拒绝关闭任务。核心机制是 'hand off'/'pick up' 命令，使工作可在 Claude Code、Codex、Grok 等不同工具、账号或机器之间交接，并支持达到用量阈值时自动交接。init 生成 AGENTS.md 与技能文件供各代理读取；可选技能支持 GitHub/Jira/Azure DevOps 同步与术语表。需 Node.js 20.12.0+，通过 npm 全局安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- spec.md + ledger.jsonl 增量结构：任务领取、测试证据、追加式账本存于 git
- 'hand off'/'pick up' 两词交接，支持 auto-handoff 达 90% 用量阈值自动触发
- 7 个核心技能 + 4 个可选技能，以 /sw: 或 $sw: 前缀供 Claude Code/Codex/Grok 调用
- specweave review 将 diff 交给另一模型族做新上下文评审

## 适用场景

- 在不同 AI 编码代理（如账号额度耗尽）之间无缝交接进行中的开发任务
- 以验收标准和测试证据约束 AI 代理完成功能开发
- 多代理并行开发：每个代理一个 worktree，通过账本文件协调任务声明
- 与 GitHub/Jira/Azure DevOps 同步任务状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  Intent-first development: settle what you want before the code, hand the work between Claude, Codex, Grok and any o
> L79: The CLI is the product and runs in any tool or in CI. The skills expose it to coding agents: the plugin answers to 

## 星数曲线

```mermaid
xychart-beta
    title "anton-abyzov/specweave 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-19", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 166 --> 181
    line [167, 170, 171, 172, 173, 175, 176, 177, 178, 179, 180, 180]
```

2026-11-07 167 → 2026-12-07 180（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0c418e25e1dd` · [字段定义](../../DATASET.md)*
