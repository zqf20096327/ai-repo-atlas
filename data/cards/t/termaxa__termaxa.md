# termaxa/termaxa

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/termaxa/termaxa) · [官网](https://termaxa.com) · 组织维护

**拦截 AI 编码代理破坏性命令的 Rust 钩子，可备份回滚**

一个置于 AI 编码代理 hook 路径中的单一 Rust 二进制文件，无模型、无服务、无账号。对每条命令按仓库内策略判定 allow/ask/deny，预览后果（删除的文件、force push 丢失的提交、DROP 的行数），执行前备份以便 rollback 回滚；内置断路器按破坏意图跨拼写与 shell 计数拦截重试，并以 append-only 哈希链日志记录决策。提供 observe 模式先行观察、doctor 验证 hook 触发、replay 回放历史会话。目标用户是运行 Claude Code、Codex、Cursor、Copilot CLI 或 Hermes Agent 的开发者，包括无人值守场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按仓库内策略文件判定每条命令，预览删除/覆盖的具体后果
- 执行前自动备份（复制文件、钉住 ref、dump 表）支持 termaxa rollback
- 断路器跨 shell 拼写计数破坏意图，跨会话锁定
- append-only 哈希链审计日志，无网络调用无遥测

## 适用场景

- 无人值守运行 AI 编码代理时拦截 rm -rf、git reset --hard 等破坏性命令
- 接手项目前用 replay 回放代理历史命令评估风险
- 以 observe 模式收集数据后再切换为 enforce 强制策略
- 误操作后用回滚恢复被销毁的未提交修改

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **A gate between an AI coding agent and your shell.** Before a command runs, Termaxa shows what it would destroy, ta
> L27: Termaxa is a single Rust binary that sits in the agent's hook path, with no model, no service and no account. For e

## 星数曲线

```mermaid
xychart-beta
    title "termaxa/termaxa 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-25", "2026-12-27"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-11-28 29 → 2026-12-27 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `6d98bfd7f2a3` · [字段定义](../../DATASET.md)*
