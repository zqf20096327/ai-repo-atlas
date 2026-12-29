# slb350/open-agent-sdk-rust

⭐ 26 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/slb350/open-agent-sdk-rust) · 个人维护

**Rust SDK：对接本地/云端模型服务器构建 AI agent**

以 Rust crate 发布的 agent 开发 SDK，通过 OpenAI chat completions 与 Anthropic messages 两种协议接入本地与云端模型服务器，提供 SSE 流式输出（跨 HTTP chunk 边界缓冲）、工具调用聚合与自动执行、生命周期 hooks、FinishReason 终止原因报告及重试逻辑。面向想在自有硬件上以本地 OpenAI 兼容端点（LM Studio、Ollama、llama.cpp server、vLLM 等）运行 agent 的 Rust 开发者，也支持指向云厂商。不直接支持仅限云厂商 SDK 的 API（Bedrock、Vertex 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双协议接入：OpenAI chat completions 与 Anthropic messages 按端点选择
- SSE 流式输出跨传输 chunk 边界缓冲，处理无 finish_reason 的服务器行为
- 工具调用聚合、自动执行与生命周期 hooks
- 每条流以 StreamEvent::Finish 报告终止原因（Length/Stop/Unspecified）

## 适用场景

- 在本地模型服务器上构建无需云 API 的 Rust agent
- 开发代码审查、数据分析、研究助手等 agent 应用
- 接入 LM Studio/Ollama/vLLM 等 OpenAI 兼容端点
- 需要区分截断与正常结束的流式结构化输出场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: Open Agent SDK (Rust) provides a clean, streaming API for working with local and cloud model servers over two wire 
> L3: > Build AI agents in Rust, over OpenAI chat completions or Anthropic messages
> L45: - **LM Studio** - `http://localhost:1234/v1`

## 星数曲线

```mermaid
xychart-beta
    title "slb350/open-agent-sdk-rust 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-30 26 → 2026-12-29 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6f6366079f10` · [字段定义](../../DATASET.md)*
