# T0ha/camelot

⭐ 29 · Elixir · GPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/T0ha/camelot) · [官网](https://camelotai.tech) · 个人维护

**自托管看板：让编码 Agent 在 GitHub issue 上干活，人审批每个计划**

以看板形式调度多个编码 Agent CLI（Claude Code、Kimi Code、Codex、Antigravity），每个任务在独立容器中运行。Agent 从看板或 GitHub Issues 领取任务，先提交计划，用户批准后才写入代码并开 PR，合并需人工 review；运行按用量限额调度。提供实时会话流、按项目可定制的提示词模板、工具白名单权限。后端为 Elixir/Phoenix，要求 PostgreSQL；支持自托管，亦有免费公测的 Cloud 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- human-in-the-loop：Agent 先出计划，批准后才写代码与合并
- 多 Agent 并行调度，按用量限额排期，6 阶段工作流
- GitHub 原生：issue 同步、PR 跟踪、CI 检查，合并后任务自动完成
- 自托管部署，代码不离开本地基础设施

## 适用场景

- 让编码 Agent 后台处理我的 GitHub issue 积压任务
- 团队希望所有 Agent 产出经人工审批后再合并
- 在同一看板上并行运行多个编码 Agent

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L16: 🏰 Camelot AI runs Claude Code, Kimi Code, Codex and Antigravity on your GitHub issues, each in
> L18: you approve it. Runs are scheduled around your usage limits, and nothing merges
> L31: 2. **AI agents pick up tasks**, write a plan, and wait for your approval
> L39: - **Multi-agent coordination** — Run Claude Code, Kimi Code, Codex and Antigravity agents in parallel across projec

## 星数曲线

```mermaid
xychart-beta
    title "T0ha/camelot 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 22 --> 30
    line [23, 24, 25, 26, 27, 28, 29, 29]
```

2026-11-24 23 → 2026-12-23 29（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d20f0f85e794` · [字段定义](../../DATASET.md)*
