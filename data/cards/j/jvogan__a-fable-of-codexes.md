# jvogan/a-fable-of-codexes

⭐ 56 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/jvogan/a-fable-of-codexes) · 个人维护

**让 Claude 调度 Codex 工作者集群的 Claude Code 技能**

一个 Claude Code 技能（campaign-conductor），把 Claude 设定为指挥者，向并行的 OpenAI Codex 工作者分派实现任务，并按 campaign/wave/squad 组织：每个写入者独占 git worktree，工作者返回固定 schema 的 JSON 报告，Codex 与 Claude 互相评审 diff，状态文件存于仓库 docs/campaign-hq/ 以便跨会话恢复。依赖 Claude Code 与 OpenAI Codex CLI，可通过 npx skills add 或 git clone 手动复制安装。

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

- 按角色组织的多模型编队表（conductor/worker/leaf/squad lead/scout 等）
- 每个写入者一个 git worktree，支持并行 wave 派发与收集
- 固定 schema JSON 报告与跨模型 review gate（Codex 评 Claude diff，反之亦然）
- campaign 状态存于仓库，后续会话可恢复

## 适用场景

- 在大型代码库中并行派发多个 AI 编码任务并统一整合
- 用另一模型家族对关键改动做只读第二意见评审
- 跨会话持续推进多阶段改造计划

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: A Claude Code skill that makes Claude the conductor of a fleet of OpenAI Codex
> L10: workers. Claude Fable 5.2 plans the work, dispatches parallel Codex workers on
> L50: The skill is campaign-conductor.

## 星数曲线

```mermaid
xychart-beta
    title "jvogan/a-fable-of-codexes 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-12-07"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-07 55 → 2026-12-07 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c5a1dfe34292` · [字段定义](../../DATASET.md)*
