# lopes-felipe/f5

⭐ 16 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lopes-felipe/f5) · 个人维护

**给开发者并行运行多家 coding agent 的桌面/网页工作台**

F5 是面向 coding agent 的桌面与网页工作区，可运行 Codex、Claude Code、Cursor、OpenCode、Grok 等内置 agent 及自定义 ACP agent，并把它们编排为多模型工作流：竞争式方案、交叉评审、合并、实现与代码评审，每一步可指定不同的 provider 与模型。支持带 diff、checkpoint、终端与 worktree 的线程管理，可从 GitHub/GitLab/Bitbucket/Azure DevOps/Forgejo 评审 PR，并跟踪 token、费用与账户限额。Windows x64 提供稳定桌面版，macOS 为 Apple Silicon 预览版，所有平台提供 CLI；亦可从源码构建（需 Bun≥1.3.9、Node.js≥24.13.1、Git）。项目自称非常早期，可能存在破坏性变更；为 T3 Code 的 fork，保留 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个工作流步骤可指定不同 provider 与模型的多模型编排
- 线程级 diff、checkpoint 与独立 worktree，一消息多模型并行
- 跨 GitHub/GitLab/Bitbucket/Azure DevOps/Forgejo 的 PR 评审
- token、费用与账户限额跟踪；不发遥测数据

## 适用场景

- 让两个模型分别出实现方案再由第三个合并
- 两个评审 agent 独立审查分支并汇总成排名报告
- 在一个界面管理多个 coding agent 的线程与成本

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A desktop and web workspace for coding agents, where each step of a workflow can run on a different provider and mo
> L7: F5 runs Codex, Claude Code, Cursor, OpenCode, Grok, Antigravity, Muse Code, Pi and custom ACP agents against your
> L34: - **Use eight built-in providers plus custom ACP agents**, several accounts each → Provider prerequisites

## 星数曲线

```mermaid
xychart-beta
    title "lopes-felipe/f5 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-24", "2026-12-29"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-11-30 14 → 2026-12-29 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4eaf87db38e7` · [字段定义](../../DATASET.md)*
