# nyo16/nous

⭐ 14 · Elixir · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/nyo16/nous) · 个人维护

**给 Elixir 开发者的多 provider LLM agent 框架**

Elixir 语言的 agent 框架，发布于 Hex.pm：提供 generate_text/stream_text 文本生成、结构化数据抽取（output_type/Ecto schema）、带工具调用的 agent 循环、对话上下文延续、LiveView 流式集成，并通过 Conduit MCP 作为 MCP 客户端连接远程工具。通过模型字符串前缀切换托管 API 与本地推理服务，支持 fallback 备选模型链与工具调用审批。包含 Nous Eval 离线评估与 Decision Model 分类。当前为 pre-1.0，minor 版本可能含破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 provider 模型字符串前缀（openai/anthropic/gemini/ollama/vllm 等）与 fallback 链
- 通过 Conduit MCP 作为 MCP 客户端，按 agent 选择远程工具
- 工具调用前审批控制与 Nous UI/Langfuse/OTLP/Kafka 监控导出
- Nous Eval 离线评估，无需 API key 即可在 CI 比较

## 适用场景

- 在 Phoenix/LiveView 应用中流式输出 LLM 回复
- 给 agent 配置 Elixir 函数或 MCP 工具完成多步任务
- 用本地模型（Ollama/vLLM）运行结构化分类与抽取
- 在 CI 中无凭据比较模型或提示词方案

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Build agents or classify data in Elixir.** Use a decision model for a typed answer without generating text. For mu
> L167: ## Supported providers
> L175: |Local model server|`ollama:`, `lmstudio:`, `vllm:`, `sglang:`|Start the server and use its loaded model ID. Pass 

## 星数曲线

```mermaid
xychart-beta
    title "nyo16/nous 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a289b39ebe6e` · [字段定义](../../DATASET.md)*
