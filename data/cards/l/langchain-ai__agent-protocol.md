# langchain-ai/agent-protocol

⭐ 709 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/langchain-ai/agent-protocol) · [官网](https://langchain-ai.github.io/agent-protocol/api.html) · 组织维护

**服务 LLM agent 生产部署的框架无关 API 协议规范**

定义一套框架无关的 REST API 规范，用于在生产环境服务 LLM agent，围绕 Runs（执行 agent）、Threads（多轮状态与并发控制）、Store（长期记忆 CRUD/搜索）、Agents（schema 内省）四组端点组织，并以 OpenAPI 规范与 JSON spec 发布。附带 Pydantic V2 + FastAPI 自动生成的 Python server stub、TypeScript/Python 实现示例与 Hurl 格式的调用旅程示例。LangGraph Platform 实现其超集；消息格式为 OpenAI/Anthropic 等主要 provider 格式的子集；流式传输部分已标记废弃。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Runs/Threads/Store/Agents 四组 REST 端点的 OpenAPI 规范
- 提供 FastAPI 自动生成的 Python server stub 与自托管示例
- 线程状态以 append-only 历史存储并支持并发控制
- Message 规范兼容主流 LLM provider 的消息格式子集

## 适用场景

- 为自研 agent 服务实现统一的生产部署 API
- 多轮对话场景下管理线程状态、历史与并发
- 为 agent 增加跨会话的长期记忆存储

## 场景标签

 · 领域:LLM 基础设施/Agent 协议

## 证据(README 行号)

> L3: Agent Protocol is our attempt at codifying the framework-agnostic APIs that are needed to serve LLM agents in produc
> L24: - Runs: APIs for executing an agent
> L125: Messages have emerged as a core primitive in dealing with LLMs, and as such we have first-class support for messag

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/agent-protocol 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-24"]
    y-axis "stars" 697 --> 710
    line [698, 700, 701, 703, 704, 706, 707, 708, 709]
```

2026-11-25 698 → 2026-12-24 709（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `955c96eaab1e` · [字段定义](../../DATASET.md)*
