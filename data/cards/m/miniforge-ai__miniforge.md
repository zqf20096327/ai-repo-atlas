# miniforge-ai/miniforge

⭐ 61 · Clojure · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/miniforge-ai/miniforge) · 组织维护

**约束 AI 编码 agent 行为的开源治理运行时**

Miniforge 是一个治理 AI 编码 agent 的运行时：按 agent 角色限定可用工具清单，改动需通过语法、lint、密钥、测试与策略检查，合并与部署需短时效的签名授权（merge 15 分钟、deploy 30 分钟）。主流程将书面 spec 经 Explore→Plan→Implement→Verify→Review→Release→Observe 各阶段推进到 pull request，任务各自在独立 git worktree 中运行并写事件记录，密钥在写入前脱敏。需 Babashka、agent CLI 与 gh CLI，governed 模式需 OCI 容器运行时且尚未完成。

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

- 按角色限定 agent 可用工具，未列入清单的工具被拒绝
- 合并/部署需一次性签名授权，merge 15 分钟、deploy 30 分钟有效
- spec 经八阶段流水线推进至 pull request，失败检查回流 implement
- 每个任务独立 git worktree 运行，事件记录自动脱敏密钥

## 适用场景

- 让 AI agent 从书面 spec 自动生成待审 pull request
- 限制 agent 在仓库中可执行的命令与可访问范围
- 为 agent 的合并与部署操作引入签名授权门禁

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Miniforge is an open source runtime that governs AI coding agents.
> L7: It limits what each agent can reach, checks every change before it moves on,
> L133: - An LLM backend: OpenCode CLI, Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "miniforge-ai/miniforge 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-25"]
    y-axis "stars" 59 --> 62
    line [60, 61, 61]
```

2026-11-26 60 → 2026-12-25 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7208fd11577a` · [字段定义](../../DATASET.md)*
