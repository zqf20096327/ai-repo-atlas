# miniforge-ai/miniforge

⭐ 61 · Clojure · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/miniforge-ai/miniforge) · 组织维护

**治理 AI 编码 agent 的开源运行时：约束权限、校验变更、管控合并部署**

Miniforge 是一个运行在本地、围绕 AI 编码 agent 的治理运行时。它按角色限定 agent 可用工具，要求每次变更通过语法、lint、secrets、测试与策略检查；合并与部署需持有时限签名的授权（merge 15 分钟、deploy 30 分钟）；每个任务运行在独立 git worktree，事件记录本地落盘并脱敏。主流程从 EDN/Markdown 规格经 Explore→Plan→Implement→Verify→Review→Release 各阶段产出 pull request，由人审查合并。governed 容器模式尚未完成，Codex 不受工具清单约束。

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

- 按角色限定 agent 可用工具清单，未列出的工具被拒绝
- 合并/部署需一次性签名授权，合并授权 15 分钟、部署 30 分钟
- 每个任务在独立 git worktree 运行，事件记录脱敏后落盘
- 从规格到 pull request 的多阶段流水线，失败检查可回退并限制重试次数

## 适用场景

- 让编码 agent 从书面规格自动产出 pull request 供人审查
- 限制 agent 在仓库中的工具与操作权限
- 为 agent 的合并与部署动作引入带时效的签名授权
- 并行执行多个独立任务，各自生成独立 pull request

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Miniforge is an open source runtime that governs AI coding agents.
> L14: 1. **What may run.** Each agent role has a list of allowed tools in Claude Code
> L137: - An LLM backend: OpenCode CLI, Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "miniforge-ai/miniforge 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-31"]
    y-axis "stars" 59 --> 62
    line [60, 61, 61]
```

2026-12-02 60 → 2026-12-31 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5d32c825bcdf` · [字段定义](../../DATASET.md)*
