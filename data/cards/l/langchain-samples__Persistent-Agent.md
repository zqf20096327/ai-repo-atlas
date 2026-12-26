# langchain-samples/Persistent-Agent

⭐ 269 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/langchain-samples/Persistent-Agent) · 组织维护

**基于 Managed Deep Agents 的团队 Slack 常驻 AI 助手模板**

面向企业团队的 Slack 机器人形态 AI 助手模板：提供个人记忆、目标跟踪、夜间记忆整理（dreaming）、后台研究子代理与 Playbook 工作流等机制，通过 LangSmith Tool Gateway 连接 Gmail、GitHub、Slack、Linear 等工具。默认经 LLM Gateway 使用 Kimi K3，可切换其他模型；需 LangSmith Plus/Enterprise 工作区，经 git clone 与 uv 部署。MIT 许可，自述主动行为仅在用户授权范围内并会先征询确认。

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

- 个人记忆与夜间记忆整理（dreaming）机制
- Playbook 工作流与后台研究/审查子代理
- 经 LangSmith Tool Gateway 连接 Gmail、GitHub、Slack、Linear 等工具
- 默认 Kimi K3 经 LLM Gateway 运行，可切换其他模型

## 适用场景

- 每天早上自动收到晨报与每周计划
- 让代理在后台研究竞品定价并回报
- 跟踪发布 PR 状态并在完成时通知我
- 在 Slack 频道线程中 @mention 获取帮助

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Persistent Agent is a proactive, always-on, goal-oriented agent. Think Muse or Instinct, but
> L15: A first Slack conversation: the agent greets Liam, lists his connected apps, and offers a Morning Brief, Weekly Pla
> L36: The agent runs on **Kimi K3 through the LLM Gateway**

## 星数曲线

```mermaid
xychart-beta
    title "langchain-samples/Persistent-Agent 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 129 --> 281
    line [141, 170, 179, 187, 192, 196, 199, 200, 202, 204, 221, 229, 231, 236, 237, 242, 244, 247, 249, 250, 251, 252, 253, 258, 262, 269]
```

2026-11-27 141 → 2026-12-26 269（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `960734542563` · [字段定义](../../DATASET.md)*
