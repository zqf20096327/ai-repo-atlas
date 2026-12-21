# aw3703/batchin-public

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/aw3703/batchin-public) · [官网](https://batchin.tech) · 组织维护

**面向开发者的可验证模型 API 网关，统一 OpenAI/Anthropic 协议接入开源模型**

BatchIn 是一个 USD 计费的模型 API 网关，提供 OpenAI（/v1/chat/completions、/v1/responses）与 Anthropic（/v1/messages）双协议兼容接口，聚合 Kimi、DeepSeek、Qwen、GLM、MiniMax 等开源模型目录。用户通过设置 ANTHROPIC_BASE_URL 或 OPENAI_BASE_URL 指向其端点接入，无需改写 SDK。每次计费执行生成 Ed25519 签名的 VaaS 执行凭据，可离线验证；附带物理世界基准评测样例与 TS/Python SDK、MCP Server、CLI 等包。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 双协议兼容 API，改环境变量即可接入
- 每次计费执行生成 Ed25519 签名的 VaaS 执行凭据，支持离线验证
- 开源模型目录（Kimi/DeepSeek/Qwen/GLM/MiniMax 等）含上下文与 USD 定价表
- monorepo 内含 TS/Python SDK、Vercel AI SDK Provider、MCP Server、CLI 与 VaaS 验证 SDK

## 适用场景

- 让 Claude Code/Cursor 等编码 agent 通过单一网关调用多个开源模型
- 为需要可验证执行凭据的计费/审计场景提供 VaaS 接入
- 本地运行物理世界基准评测样例对比不同后端模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: ### Verifiable Open-Source Model Gateway · OpenAI & Anthropic Dual-Protocol API · VaaS Execution Receipts
> L22: Coding agents (**Claude Code**, **Cline**, **Roo Code**, **Cursor**, **OpenHands**) burn millions of tokens on long
> L25: - **Drop-In Claude Code & Agent Harnesses**: Point `ANTHROPIC_BASE_URL` or `OPENAI_BASE_URL` to `api.batchin.tech`—

## 星数曲线

```mermaid
xychart-beta
    title "aw3703/batchin-public 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 72 --> 90
    line [89, 81, 73, 73]
```

2026-11-22 89 → 2026-12-21 73（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f8ef5ceb647d` · [字段定义](../../DATASET.md)*
