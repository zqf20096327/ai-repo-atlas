# agentogami/agentogami

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/agentogami/agentogami) · [官网](https://agentogami.com) · 组织维护 · 中文 README

**帮助开发者以对话方式设计、测试并部署受治理的 AI agent**

提供一套自托管 agent 构建平台：内置的 AI 工程师（the Brain）通过对话访谈用户需求，生成类型化工具与 agent.yaml，并在上线前运行内置黄金自测试与评分。内核基于 PydanticAI，写入操作需 SHA-256 哈希绑定的人工审批，密钥以 vault 引用形式持有，模型调用经单一 Model Gateway 控制。交付通道包括 OpenAI 兼容 /v1、Streamable HTTP MCP、网页聊天与 Widget。Apache 2.0 许可，多语言文档，含 25,700+ 离线测试。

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

- 对话式 Brain 设计 agent 并生成 agent.yaml 与类型化工具
- SHA-256 哈希绑定的人工写审批，模型与 MCP 调用方不可自批准
- Vault 密钥引用，prompt/日志/导出不持有原始值
- 交付通道：OpenAI 兼容 /v1 + /mcp + Web Chat + Widget + 单容器 Appliance

## 适用场景

- 以对话方式快速生成带治理约束的业务 agent
- 构建需人工审批的退款/写操作类 agent 流程
- 将自有 agent 以 MCP 服务器接入 Claude Code、Cursor 等客户端

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Fold an idea into a governed AI agent.
> L4:  A resident AI engineer designs, tests, and ships your agent in conversation — on a deterministic kernel where every
> L50: ## 2-Minute Quickstart (Docker Compose)

## 星数曲线

```mermaid
xychart-beta
    title "agentogami/agentogami 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-25"]
    y-axis "stars" 2 --> 9
    line [3, 4, 8, 8]
```

2026-12-14 3 → 2026-12-25 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8d75098cd9f5` · [字段定义](../../DATASET.md)*
