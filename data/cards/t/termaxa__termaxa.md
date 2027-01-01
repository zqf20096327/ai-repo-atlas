# termaxa/termaxa

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/termaxa/termaxa) · [官网](https://termaxa.com) · 组织维护

**拦截 AI 编码代理破坏性 shell 命令并提供回滚的 Rust 钩子**

一个位于代理钩子路径上的单一 Rust 二进制程序：在命令执行前按仓库内策略判定放行/询问/拒绝，预览命令后果（将删除的文件、强推丢失的提交、DROP 影响的行数），执行前备份以便 termaxa rollback 撤销；跨 shell 统计破坏性意图的熔断器阻止反复重试，所有判定写入仅追加的哈希链审计日志。无模型、无服务、无账号，report/replay 不做网络调用。面向独立或无人值守运行 Claude Code、Codex、Cursor、Copilot CLI、Hermes Agent 的开发者。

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

- 执行前预览命令后果并自动备份，支持 rollback 撤销
- 复合命令按最危险片段判定，熔断器跨 shell 统计破坏性意图
- 策略为仓库内可评审的 policy.yaml，配 observe 模式先行观察
- doctor 探测钩子是否真正触发，replay 读取历史 transcript 回溯判定

## 适用场景

- 无人值守运行 AI 编码代理时拦截 rm -rf、git reset --hard 等命令
- 新项目接入前用 replay 统计历史命令中有多少会被询问
- 以 observe 模式收集数据后逐步切换到 enforce 强制执行

## 场景标签

 · 领域:开发者工具/AI 代理安全

## 证据(README 行号)

> L5: **A gate between an AI coding agent and your shell.** Before a command runs, Termaxa shows what it would destroy, ta
> L27: Termaxa is a single Rust binary that sits in the agent's hook path, with no model, no service and no account. For e
> L29: 1. **Decides** by a policy in your repository: allow, ask or deny. First matching rule wins; unmatched commands ask

## 星数曲线

```mermaid
xychart-beta
    title "termaxa/termaxa 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-25", "2027-01-01"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-12-03 29 → 2027-01-01 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `6215894d4ebf` · [字段定义](../../DATASET.md)*
