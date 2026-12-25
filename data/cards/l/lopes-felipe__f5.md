# lopes-felipe/f5

⭐ 16 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/lopes-felipe/f5) · 个人维护

**桌面/Web 工作台：让编码 agent 多模型并排运行与协作**

F5 提供桌面与 Web 工作区，用于运行 Codex、Claude Code、Cursor、OpenCode、Grok、Antigravity、Muse Code、Pi 及自定义 ACP agent。支持多模型工作流（方案竞争、交叉评审、合并、实现与代码评审），每步可指定不同的 provider 与模型；线程带 diff、检查点、终端与 next-turn 队列，每线程独立 worktree；可从 GitHub/GitLab/Bitbucket/Azure DevOps/Forgejo 评审 PR，并跟踪 token、成本与账户限额。Windows x64 提供首个稳定桌面版，macOS 为 Apple Silicon 预览版；无遥测；为 T3 Code 的 fork，保留 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多模型工作流：竞争方案、交叉评审、合并 agent 与实现 agent 串联
- 一线程一 worktree，一条消息可同时发送给多个模型
- 跨 GitHub、GitLab、Bitbucket、Azure DevOps、Forgejo 的 PR 评审
- token、成本与账户限额跟踪；无遥测

## 适用场景

- 让两个模型分别实现同一功能并交叉评审后合并
- 多模型独立评审一个分支并汇总成排序报告
- 跟踪各编码 agent 账户的 token 与成本消耗

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A desktop and web workspace for coding agents, where each step of a workflow can run on a different provider and mo
> L7: F5 runs Codex, Claude Code, Cursor, OpenCode, Grok, Antigravity, Muse Code, Pi and custom ACP agents against your
> L9: implementation and code review, with every step on the provider and model you pick.

## 星数曲线

```mermaid
xychart-beta
    title "lopes-felipe/f5 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10 --> 17
    line [11, 14, 15, 16, 16]
```

2026-11-29 11 → 2026-12-25 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `be690e086696` · [字段定义](../../DATASET.md)*
