# datarobot-community/datarobot-long-running-agent

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/datarobot-community/datarobot-long-running-agent) · 组织维护

**在 DataRobot 上构建长运行 AI Agent 的应用模板**

面向在 DataRobot 平台上部署 Agent 的开发者的应用模板：后端以 FastAPI 运行 LangGraph deep agent，前端为 assistant-ui 聊天界面，整体作为一个 DataRobot workload 部署。聊天历史与 checkpoint 存于 DataRobot Memory Service，等待人工审批的运行可在重启与重新部署后恢复。默认通过 DataRobot LLM Gateway 调用模型，也可配置指向服务 OpenAI chat completions 接口的自定义 workload。通过 dr CLI 与 task 命令完成本地运行与部署，可选插件提供 OAuth、MCP 工具、SQL、A2A、长期记忆与 guardrails。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph deep agent + FastAPI + assistant-ui 的单 workload 部署模板
- 聊天历史与 checkpoint 存于 DataRobot Memory Service，审批暂停可跨重启恢复
- 可选插件扩展 OAuth、MCP 工具、SQL、A2A、长期记忆与 guardrails
- human-in-the-loop：工具可配置审批策略

## 适用场景

- 在 DataRobot 平台上快速搭建带聊天界面的长运行 Agent
- 需要人工审批环节且运行需跨重启持续的 Agent 工作流
- 以 examples/travel 为参照定制自己的工具、技能与子 Agent

## 场景标签

`Agent 框架` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L23: An application template for building long-running agents on DataRobot. It runs a
> L24: LangGraph deep agent behind a FastAPI backend, with
> L25: an assistant-ui chat frontend, deployed as one DataRobot

## 星数曲线

```mermaid
xychart-beta
    title "datarobot-community/datarobot-long-running-agent 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `abe04697b7c5` · [字段定义](../../DATASET.md)*
