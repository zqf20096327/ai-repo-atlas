# termaxa/termaxa

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/termaxa/termaxa) · [官网](https://termaxa.com) · 组织维护

**拦截 AI 编码代理破坏性 shell 命令的 Rust 安全钩子**

以单一 Rust 二进制形式运行在 coding agent 的 hook 路径上，在命令执行前按仓库内策略文件判定 allow/ask/deny，展示删除将影响的文件、force push 将丢失的提交、DROP 将移除的行数等后果，并先行备份以便 rollback 撤销；带跨拼写计数的熔断器与哈希链审计日志，无模型、无服务、无账号。支持 Claude Code、Codex、Cursor、Copilot CLI、Hermes Agent 等接线，提供 observe 模式与 doctor/report/replay 工具。适合无人值守运行 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令执行前预览后果（删除文件、丢失提交、DROP 行数）并先备份可回滚
- 熔断器跨拼写与 shell 计数破坏性意图，第三次变体直接拒绝
- 哈希链 append-only 审计日志，记录每次判定
- replay 可回放本机 agent 历史命令并逐条判定

## 适用场景

- 无人值守运行 AI 编码代理前设置命令防护门
- 观察模式统计 agent 会触发多少询问再决定启用强制模式
- 事后回放 agent 历史命令，评估采用前的影响面

## 场景标签

 · 领域:开发者工具/agent 安全

## 证据(README 行号)

> L5: **A gate between an AI coding agent and your shell.** Before a command runs, Termaxa shows what it would destroy, ta
> L27: Termaxa is a single Rust binary that sits in the agent's hook path, with no model, no service and no account. For e
> L80: termaxa init --claude-code --observe    # or --codex, --cursor, --copilot

## 星数曲线

```mermaid
xychart-beta
    title "termaxa/termaxa 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-11-25 29 → 2026-12-24 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4bf3a22fad16` · [字段定义](../../DATASET.md)*
