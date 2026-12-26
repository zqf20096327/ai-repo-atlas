# myk-d/relay

⭐ 4 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/myk-d/relay) · 个人维护

**给小型团队用编码代理交付软件的轻量方法与 CLI**

Relay 为使用编码代理开发软件提供一套方法与小型 CLI：项目先做一次规划（项目地图、产品文档），每个任务在独立会话与 worktree 中交付为可审查的 PR，各阶段产出短文档供下一阶段读取而非重读代码。内置九个角色化代理（product/architect/qa 等）、六种编码代理接入、六种任务跟踪器与本地仪表盘；通过会话拆分与子代理构建降低缓存读取成本，每个步骤写入 handoff.md 与 state.json 以支持中断续做。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个角色代理各写一份文档，模型分层可在配置中映射
- 每任务独立会话、worktree 与测试门禁，产出 PR
- relay-continue 从 handoff 接续，任何代理可接手
- 支持 Claude Code/Codex/Gemini CLI/Cursor 等六种编码代理

## 适用场景

- 用编码代理从零搭建新项目并逐步交付功能
- 把大特性拆成故事与任务分发给多个代理会话
- 让代理读取 Jira/Linear 等跟踪器条目生成任务并提 PR
- 对已交付特性做多角色评审与回顾复盘

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Build software with coding agents the way a small team would: plan once, then ship one task per session, each endi
> L40: Version 1.x: the method end to end — a new project from nothing (`relay-start`), estimates in person-days (`relay-e
> L102: - **Agents and trackers.** Claude Code, Codex, Antigravity, Gemini CLI, Cursor, Copilot. Tasks in markdown, GitHub

## 星数曲线

```mermaid
xychart-beta
    title "myk-d/relay 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a9bd0b0d2aab` · [字段定义](../../DATASET.md)*
