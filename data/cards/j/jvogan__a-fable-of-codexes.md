# jvogan/a-fable-of-codexes

⭐ 57 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/jvogan/a-fable-of-codexes) · 个人维护

**让 Claude 指挥 Codex 工作者集群的 Claude Code 编排技能**

一个名为 campaign-conductor 的 Claude Code skill：以 Claude 作为指挥者，规划任务并向并行的 OpenAI Codex 工作者派发实现工作，用 git worktree 隔离并行写入，按 campaign/wave/squad 分层组织，强制 JSON 报告与交叉模型评审门。战役状态写入仓库 docs/campaign-hq/ 目录以便会话恢复。要求 Claude Code 与 OpenAI Codex CLI，可选安装其他 agent CLI 提供跨模型只读第二意见。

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

- 按角色分工的多模型舰队表：指挥/实现/设计/侦察/查询各有专属模型与 effort 配置
- git worktree 实现多 worker 并行写入互不冲突，campaign 状态存于仓库可跨会话恢复
- 交叉评审门：Codex 评审 Claude 的 diff，Claude 评审 Codex 的 diff，高风险任务可运行 bake-off
- LEARNINGS.md 记录派发结果与纠正，超约 40 行压缩为常设规则

## 适用场景

- 在大仓库中并行派发多个 agent 完成批量实现任务
- 需要跨模型交叉评审以把关代码变更的项目
- 希望任务规划与实现分离、保持主会话上下文不被占用的 agentic 工作流

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: A Claude Code skill that makes Claude the conductor of a fleet of OpenAI Codex
> L128: - **Claude Code**, with Fable 5.2 or Opus 5.5 as the session model. The skill

## 星数曲线

```mermaid
xychart-beta
    title "jvogan/a-fable-of-codexes 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-14", "2026-12-22"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-11-23 56 → 2026-12-22 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9cc2e98b599f` · [字段定义](../../DATASET.md)*
