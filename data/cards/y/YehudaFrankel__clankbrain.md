# YehudaFrankel/clankbrain

⭐ 15 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/YehudaFrankel/clankbrain) · [官网](https://clankbrain.vercel.app) · 个人维护

**为 Claude Code 提供跨会话记忆与工作流的开箱配置套件**

Clankbrain 是一个针对 Claude Code 的预制配置包：在 Claude Code 原有 hooks/skills/auto-memory 机制之上，提供已接线的 hooks（捕捉纠正、检查笔记过期、写会话日志、压缩时保护记忆）、Markdown 格式的结构化记忆文件（lessons/decisions/errors/regret）、Start/End Session 例程，以及仓库内 36 个（默认装 19 个）可复用工作流，并带 /evolve 基于失败历史重写工作流。安装需 Claude Code、Python 3.7+ 与 Node.js，Lite/Full 两种规模可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动 hooks：纠正转教训、笔记过期检查、会话日志、压缩期记忆保护
- 19 个默认安装的核心工作流（仓库共 36 个），含 /evolve 失败自修复机制
- Markdown 记忆文件可读可编辑、可 git 跟踪，支持团队私有仓库同步
- Lite/Full 两档安装，无 API key、无数据库依赖

## 适用场景

- 长期项目中让 Claude Code 跨会话记住教训与决策
- 团队通过私有 git 仓库共享 lessons 与 decisions
- 复用现成的 /fix-bug、/plan、/search-first 等工作流

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Clankbrain is a ready-made setup for Claude Code.** It adds automatic hooks, organized memory files, a start-and-e
> L17: - **Building blocks.** Hooks (small scripts that run at set moments), skills (saved instructions), subagents and pl
> L29: |Skills as a feature|**19 core workflows installed by default (36 in the repo)**, plus a score for each skill and a

## 星数曲线

```mermaid
xychart-beta
    title "YehudaFrankel/clankbrain 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `737634c072e4` · [字段定义](../../DATASET.md)*
