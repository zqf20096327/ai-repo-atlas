# synapseorch-ai/synapse-ai

⭐ 345 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/synapseorch-ai/synapse-ai) · [官网](https://synapseorch.com) · 组织维护

**自托管 AI 工作流平台：描述任务、审批计划、任意模型运行**

面向企业的开源 AI 工作流引擎，AGPL-3.0，可自托管且无遥测。用户用自然语言描述任务，Synapse AI 助手生成包含步骤、模型选择、成本估算与签批点的计划，经人工批准后按计划执行；每次运行按批准路径进行，可设每轮花费上限。支持 23+ provider 密钥、OpenAI 兼容端点与本地 Ollama 模型，工具接入含 MCP server、REST/OpenAPI、SQL 等；签批可经 Slack/Telegram 等渠道回答。提供 CLI、REST API、MCP server 与 OpenAI 兼容端点供外部调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言生成工作流计划，批准后按路径执行（human-in-the-loop 签批）
- 23+ provider 密钥、OpenAI 兼容端点、Ollama 本地模型，每步可用不同模型
- 工具接入支持 MCP server（本地/远程、OAuth）、REST/OpenAPI、Python 函数、SQL
- 成本估算、逐步骤成本展示与每轮花费上限；Scale 模式用 Redis/Postgres/S3 扩展

## 适用场景

- 把销售跟进、营销内容、客服回复等业务流程交由审批过的 AI 工作流定时执行
- 在本地模型上运行工作流，提示词不出本机
- 从 Claude、ChatGPT 或 Cursor 通过 MCP server 构建和运行工作流
- 用 CLI 脚本化运行工作流并对人工签批点作答

## 场景标签

`工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: **This repository is the open-source engine.** Self-host it with any model, AGPL-3.0: no account, no licence check,
> L101: |**Any model**|Your own keys for 23+ providers, any OpenAI-compatible endpoint, local models through Ollama, or th
> L103: |**Use it from anywhere**|A command line, a versioned REST API, an MCP server for Claude, ChatGPT and Cursor, and 

## 星数曲线

```mermaid
xychart-beta
    title "synapseorch-ai/synapse-ai 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-28"]
    y-axis "stars" 341 --> 347
    line [342, 344, 345, 346, 345, 345]
```

2026-11-29 342 → 2026-12-28 345（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `635a272f6f17` · [字段定义](../../DATASET.md)*
