# langchain-samples/Persistent-Agent

⭐ 244 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/langchain-samples/Persistent-Agent) · 组织维护

**面向企业团队的 Slack 常驻目标型 AI 助手**

以单个 Slack 机器人形式部署的常驻 agent，为团队成员提供个人记忆、目标跟踪、后台异步子代理、夜间的记忆整理任务（Dreaming），以及可配置的 Playbook 工作流。通过 LangSmith Tool Gateway 以 MCP 方式接入 Gmail、GitHub、Slack、Linear 等内置集成与自定义 MCP 服务器，支持浏览器操作网页。部署依赖 LangSmith Plus 或 Enterprise 计划的工作区，通过 `uv` 安装并使用 `mda deploy` 命令部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 个人记忆与目标跟踪，后台运行研究与评审子代理
- 通过 LangSmith Tool Gateway 接入 20+ OAuth 集成与 API key 集成
- Playbook 机制沉淀团队工作流与组织知识
- 夜间记忆清理与整合任务

## 适用场景

- 团队在 Slack 中 @ 提及机器人获取研究、评审协助
- 为成员生成 Morning Brief、Weekly Planner 等例行内容
- 让 agent 后台推进个人目标并整理记忆

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Persistent Agent is a proactive, always-on, goal-oriented agent. Think Muse or Instinct, but
> L25: - **Integrations**: uses LangSmith Tool Gateway to access tools such as Gmail, GitHub, Slack, and Linear
> L33: - A LangSmith workspace on a Plus or Enterprise plan

## 星数曲线

```mermaid
xychart-beta
    title "langchain-samples/Persistent-Agent 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 11 --> 263
    line [32, 141, 170, 179, 187, 192, 196, 199, 200, 202, 204, 221, 229, 231, 236, 237, 242]
```

2026-11-26 32 → 2026-12-16 242（+210）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `96b83b1029e1` · [字段定义](../../DATASET.md)*
