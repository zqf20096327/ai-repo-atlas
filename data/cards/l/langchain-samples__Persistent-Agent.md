# langchain-samples/Persistent-Agent

⭐ 202 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/langchain-samples/Persistent-Agent) · 组织维护

**基于 Slack 的团队常驻目标型 AI 助手机器人**

一个部署在 Slack 中的常驻 agent：为每个用户维护记忆与目标，夜间任务整理记忆，支持后台运行的 playbook 与异步研究/审查子代理；通过 LangSmith Tool Gateway 的 MCP 工具接入 Gmail、GitHub、Slack、Linear 等服务，并具备浏览器操作能力。构建于 Managed Deep Agents（MDA），依赖 LangSmith Plus/Enterprise 工作区，用 uv 克隆安装并经 mda deploy 部署，模型可配置 Anthropic/OpenAI key 或 LLM Gateway。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每用户个人记忆与目标跟踪，后台推进任务
- Playbook 机制沉淀团队工作流与组织知识
- 经 LangSmith Tool Gateway 接入约二十余种 OAuth 集成与 API key 类工具
- 支持浏览器操作与异步子代理

## 适用场景

- 在 Slack 中让团队共用一个常驻助手处理日常工作
- 让 agent 夜间自动整理记忆并推进个人目标
- 通过 playbook 推广团队标准化工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: it can run in the background to take work off your plate. Built on
> L13: (MDA).
> L33: - A LangSmith workspace on a Plus or Enterprise plan

## 星数曲线

```mermaid
xychart-beta
    title "langchain-samples/Persistent-Agent 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 15 --> 219
    line [32, 141, 170, 179, 187, 192, 196, 199, 200, 202, 202]
```

2026-11-26 32 → 2026-12-08 202（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e7562f2367f4` · [字段定义](../../DATASET.md)*
