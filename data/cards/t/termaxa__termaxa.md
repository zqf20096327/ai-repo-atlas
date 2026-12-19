# termaxa/termaxa

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/termaxa/termaxa) · [官网](https://termaxa.com) · 组织维护

**拦截 AI 编码代理破坏性命令的 Rust 钩子，先备份再放行**

单个 Rust 二进制，置于编码代理的钩子路径中：每条 shell 命令按仓库内策略判定 allow/ask/deny，预览其实际后果（删除的文件、丢失的提交、DROP 的行），执行前备份以便 rollback 回滚；带断路器按破坏意图计数跨拼写与 shell 拦截重试，决策写入仅追加哈希链日志。无模型、无服务、无账号，报告本地生成无遥测。支持 observe 观察模式先行，通过 hook 接入 Claude Code/Codex/Cursor/Copilot CLI/Hermes Agent。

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

- 按策略预判命令后果（文件/提交/表行）并在执行前备份，支持 rollback
- 断路器跨 shell 与拼写统计破坏意图并阻断（默认阈值 2）
- append-only 哈希链审计日志，replay 可复判代理历史命令
- 提供 brew/cargo/winget/scoop 多渠道安装与 doctor 钩子自检

## 适用场景

- 无人值守运行 Claude Code 等 AI 编码代理前加固 shell 安全
- 审计代理已执行的历史命令中有多少破坏性操作
- 团队在 PR 中评审并固化仓库级命令策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **A gate between an AI coding agent and your shell.** Before a command runs, Termaxa shows what it would destroy, ta
> L27: Termaxa is a single Rust binary that sits in the agent's hook path, with no model, no service and no account. For e
> L80: termaxa init --claude-code --observe    # or --codex, --cursor, --copilot

## 星数曲线

```mermaid
xychart-beta
    title "termaxa/termaxa 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-20 29 → 2026-12-19 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7ebb94905dce` · [字段定义](../../DATASET.md)*
