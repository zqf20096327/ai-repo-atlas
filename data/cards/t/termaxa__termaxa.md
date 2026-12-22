# termaxa/termaxa

⭐ 32 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/termaxa/termaxa) · [官网](https://termaxa.com) · 组织维护 · 中文 README

**为 AI 编码代理拦截破坏性命令并自动备份的安全门**

一个 Rust 单二进制，位于编码代理（Claude Code、Codex、Cursor、Copilot CLI、Hermes Agent）的 hook 路径中：命令执行前按仓库内策略判定允许/询问/拒绝，预览实际后果（将删除的文件、丢失的提交、被 DROP 的行），执行前先行备份以支持 rollback。带熔断器跨拼写追踪破坏意图、hash 链式 append-only 审计日志、doctor 探测 hook 是否生效、replay 读取代理历史转录做回溯判定。无模型、无服务、无账号；提供 observe 模式先观察后强制。非沙箱，作者声明与沙箱互补。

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

- 命令执行前预览后果并自动备份，termaxa rollback 可撤销
- 熔断器跨 shell/拼写统计破坏意图，第三次变体直接拒绝
- append-only hash 链审计日志，supervised 模式下代理无法触达
- replay 读取 Claude Code/Codex 历史转录，回溯评估策略影响

## 适用场景

- 无人值守运行 AI 编码代理时拦截 rm -rf、git reset --hard 等命令
- 破坏性命令执行后通过备份回滚恢复未提交的工作
- 接手他人项目前 replay 审查代理历史命令的风险频率
- 团队以 PR 评审方式管理仓库级命令策略

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A gate between an AI coding agent and your shell.** Before a command runs, Termaxa shows what it would destroy, ta
> L27: Termaxa is a single Rust binary that sits in the agent's hook path, with no model, no service and no account. For e
> L29: 1. **Decides** by a policy in your repository: allow, ask or deny. First matching rule wins; unmatched commands ask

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `69fdaaf57156` · [字段定义](../../DATASET.md)*
