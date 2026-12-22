# termaxa/termaxa

⭐ 32 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/termaxa/termaxa) · [官网](https://termaxa.com) · 组织维护 · 中文 README

**AI 编码 agent 执行破坏性命令前的拦截、备份与回滚网关**

一个 Rust 单二进制工具，嵌入 Claude Code、Codex、Cursor、Copilot CLI、Hermes Agent 等 agent 的 hook 路径，在 shell 命令执行前按仓库内策略文件判定 allow/ask/deny，预览命令后果（删除文件、丢失提交、DROP 行数），执行前做可回滚备份，并对反复尝试破坏性命令的 agent 触发熔断；每条判定记入哈希链式追加日志。无模型、无服务、无账号，支持 observe 观察模式与 enforce 强制模式，提供 doctor/replay/report 等子命令，不做沙箱。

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

- 执行前后果预览+可回滚备份（rollback/pin ref/表导出）
- 跨拼写与 shell 的破坏性意图熔断器（阈值 2，跨会话生效）
- 追加式哈希链审计日志，supervised 模式下 agent 不可触达
- 5 种 harness 的 hook 接入（init --claude-code/--codex/--cursor/--copilot/--hermes）

## 适用场景

- 无人值守运行 Claude Code/Codex 时拦截 rm -rf、git reset --hard、DROP TABLE 等破坏性命令
- 用 observe 模式评估 agent 历史命令风险后再启用强制策略
- 误删后用 termaxa rollback 恢复文件、ref 或数据库行

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **A gate between an AI coding agent and your shell.** Before a command runs, Termaxa shows what it would destroy, ta
> L27: Termaxa is a single Rust binary that sits in the agent's hook path, with no model, no service and no account. For e
> L80: termaxa init --claude-code --observe    # or --codex, --cursor, --copilot

## 星数曲线

```mermaid
xychart-beta
    title "termaxa/termaxa 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-11-23 29 → 2026-12-22 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `264f1ed8ebdc` · [字段定义](../../DATASET.md)*
