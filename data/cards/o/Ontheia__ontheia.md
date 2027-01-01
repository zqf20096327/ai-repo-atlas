# Ontheia/ontheia

⭐ 14 · TypeScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Ontheia/ontheia) · [官网](https://ontheia.ai/) · 组织维护

**自托管多用户 AI agent 平台：多供应商、MCP 原生**

在自有基础设施上运行的 AI agent 运行平台：将专用 agent、工具、记忆、定时任务、委派整合到一个可治理的工作环境中。多供应商接入（Claude/GPT/Grok/Gemini/Ollama 及 OpenAI 兼容接口），基于 MCP 协议连接外部工具，内置 pgvector RAG 长期记忆、Chain Designer 工作流引擎、Webhook 触发与审批 Inbox。通过 Docker Compose 以预构建镜像安装，需 PostgreSQL；使用本地 Ollama 模型时数据不出服务器。采用 AGPL v3 + 商业双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 原生：agent 通过开放协议连接外部工具，新 MCP 服务器有 allowlist 校验
- pgvector RAG 记忆按 episodic/semantic/procedural/working/document 分类隔离
- Chain Designer 支持分支、循环、并行与重试的多步骤 agent 流水线
- Webhook 触发器、定时任务与带审批推送的 unattended 运行 Inbox

## 适用场景

- 在自有服务器上搭建多用户、可分权的 AI agent 工作环境
- 通过 webhook 让工单/邮件/传感器事件自动触发 agent 处理流程
- 用本地模型运行 agent，保证数据不出内网
- 为团队构建可复用的技能模块与多步骤工作流

## 场景标签

`Agent 记忆` `多智能体` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Ontheia — the self-hosted AI agent platform
> L9: Most AI setups stay fragmented: separate chats, tools, scripts, and automations with no shared memory, no continuity
> L26: - 🔗 **MCP-native** — Built on the open Model Context Protocol — connect agents to any external tool.

## 星数曲线

```mermaid
xychart-beta
    title "Ontheia/ontheia 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-19", "2027-01-01"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-03 12 → 2027-01-01 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9bc1f90be93c` · [字段定义](../../DATASET.md)*
