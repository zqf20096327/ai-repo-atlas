# termaxa/termaxa

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/termaxa/termaxa) · [官网](https://termaxa.com) · 组织维护

**给 AI 编码代理的 shell 命令把关的 Rust 钩子，先备份再拦截**

单个 Rust 二进制，作为钩子挂在 AI 编码代理与 shell 之间：命令执行前按仓库内策略判定 allow/ask/deny，展示命令的实际后果（将删除的文件、丢失的提交、被 DROP 的行），执行前复制文件/固定 ref/导出表以便 rollback 恢复；跨拼写与 shell 统计破坏意图的熔断器、追加式哈希链审计日志、replay 读取历史转录做回溯判定。无模型、无服务、无账号，不做沙箱。支持 Claude Code、Codex、Cursor、Copilot CLI、Hermes Agent 的接线方式。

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

- 命令执行前预览后果并先行备份，支持 termaxa rollback 恢复
- 熔断器跨 shell 与拼写统计破坏意图（rm/Remove-Item/del 等）
- 追加式哈希链审计日志与 termaxa report/replay 事后审计
- observe 模式先观察后强制，init 生成可提交评审的策略文件

## 适用场景

- 无人值守运行 Claude Code/Codex 等代理时拦截 rm -rf、reset --hard、DROP TABLE
- 接手他人项目前用 replay 检查代理历史命令的破坏频率
- 以 observe 模式收集数据后再切换到 enforce 强制策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **A gate between an AI coding agent and your shell.** Before a command runs, Termaxa shows what it would destroy, ta
> L27: Termaxa is a single Rust binary that sits in the agent's hook path, with no model, no service and no account. For e
> L29: 1. **Decides** by a policy in your repository: allow, ask or deny. First matching rule wins; unmatched commands ask

## 星数曲线

```mermaid
xychart-beta
    title "termaxa/termaxa 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-11-27 29 → 2026-12-26 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b31c0e66c25c` · [字段定义](../../DATASET.md)*
