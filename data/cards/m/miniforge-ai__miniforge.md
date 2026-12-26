# miniforge-ai/miniforge

⭐ 61 · Clojure · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/miniforge-ai/miniforge) · 组织维护

**治理 AI 编码 agent 的开源运行时：控制权限、校验与合并部署**

Miniforge 是一个治理 AI 编码 agent 的运行时：为每个 agent 角色限定可用工具，变更须通过语法、lint、密钥、测试与策略检查，合并与部署需签名授权。核心流程将规格（EDN 或 Markdown）经 Explore/Plan/Implement/Verify/Review/Release 等阶段推进到 pull request，由用户审查合并。依赖 Babashka、gh CLI 与 OpenCode/Claude Code/Codex CLI 后端；容器化 governed 模式尚未完成，Windows 原生为 beta。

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

- 按 agent 角色限制可用工具，未列出的工具被拒绝
- 变更通过语法/lint/密钥/测试/策略检查，合并与部署需限时签名授权
- 每个任务在独立 git worktree 运行，事件记录本地落盘并脱敏密钥
- 支持 Canonical SDLC 与 Quick Fix 两种工作流，失败检查回退到 implement

## 适用场景

- 让 AI agent 从书面规格生成 pull request，人工审查后合并
- 约束 agent 可触达的文件与工具范围
- 为团队建立 AI 变更的检查门禁与授权流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Miniforge is an open source runtime that governs AI coding agents.
> L138: - An LLM backend: OpenCode CLI, Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "miniforge-ai/miniforge 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 59 --> 62
    line [60, 61, 61]
```

2026-11-27 60 → 2026-12-26 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `037408979717` · [字段定义](../../DATASET.md)*
