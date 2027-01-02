# termaxa/termaxa

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/termaxa/termaxa) · [官网](https://termaxa.com) · 个人维护 · 中文 README

**拦截 AI 编码代理危险 shell 命令的 Rust 钩子，先备份可回滚**

位于 AI 编码代理与 shell 之间的单一 Rust 二进制钩子：每条命令执行前按仓库内策略判定允许/询问/拒绝，预览后果（将删除的文件、将丢失的提交、将清除的行），执行前备份文件与 ref 以便 rollback 撤销；跨写法统计破坏性意图的熔断器、追加式哈希链审计日志。无模型、无服务、无账号。支持 Claude Code、Codex、Cursor、Copilot CLI、Hermes Agent 的钩子接入，也审查代理的文件写入。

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

- 命令执行前预览实际后果（爆炸半径）并自动备份以便 rollback
- 熔断器按破坏性意图跨 shell 写法计数，重试也无法绕过
- 追加式哈希链审计日志与 replay/doctor/report 自检工具
- 策略为仓库内可 review 的 policy.yaml，未接受的策略不生效

## 适用场景

- 无人值守运行 AI 编码代理时拦截 rm -rf、git reset --hard 等命令
- 误删发生后用备份回滚未提交的工作
- 用 observe 模式评估代理历史命令后再切换到强制模式

## 场景标签

 · 领域:开发者工具/AI 代理安全

## 证据(README 行号)

> L5: **A gate between an AI coding agent and your shell.** Before a command runs, Termaxa shows what it would destroy, ta
> L27: Termaxa is a single Rust binary that sits in the agent's hook path, with no model, no service and no account. For e
> L80: termaxa init --claude-code --observe    # or --codex, --cursor, --copilot

## 星数曲线

```mermaid
xychart-beta
    title "termaxa/termaxa 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-25", "2027-01-02"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-12-04 29 → 2027-01-02 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `d6bdde4d64f7` · [字段定义](../../DATASET.md)*
