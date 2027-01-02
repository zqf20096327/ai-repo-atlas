# MemMachine/MemMachine

⭐ 3,103 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/MemMachine/MemMachine) · [官网](https://memmachine.ai) · 组织维护

**为 AI Agent 提供持久长期记忆的存储检索层**

开源的 AI Agent 长期记忆层：将交互内容处理为情景记忆（图数据库存储的会话上下文）与画像记忆（SQL 存储的用户事实），提供跨会话、跨重启的记忆持久化与检索。接入方式包括 Python SDK、TypeScript SDK、RESTful API 与 MCP 服务器，可配合 LangGraph、n8n、Dify 等框架使用。运行需先启动 MemMachine Server（本地、Docker 或托管平台均可）。面向构建 Agent 的开发者、研究人员与团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双记忆类型：情景记忆（图数据库）与画像记忆（SQL）
- Python/TypeScript SDK、RESTful API 与 MCP 服务器接口
- LLM 无关：可配合 OpenAI、Anthropic、Bedrock、Ollama 等使用
- 支持自托管（Docker）或云托管服务

## 适用场景

- 让客服/CRM Agent 记住客户历史与沟通阶段
- 为跨会话的 LLM 应用持久化用户偏好
- 用 LangGraph/n8n/Dify 构建带记忆的智能体工作流

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: MemMachine is an open-source **long-term memory layer** for AI agents and LLM-powered applications. It enables your
> L83: - **Developer-Friendly APIs**: Python SDK, RESTful API, TypeScript SDK, and MCP server interfaces
> L94: 1. **Agents interact via the API Layer**: Users interact with an agent, which connects to MemMachine through a REST

## 星数曲线

```mermaid
xychart-beta
    title "MemMachine/MemMachine 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3098 --> 3106
    line [3099, 3101, 3102, 3103, 3104, 3105, 3099, 3101, 3102, 3103, 3102, 3103, 3103]
```

2026-12-04 3,099 → 2027-01-02 3,103（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `7daf286c5b74` · [字段定义](../../DATASET.md)*
