# slb350/open-agent-sdk-rust

⭐ 26 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/slb350/open-agent-sdk-rust) · 个人维护

**Rust 开发者构建 AI Agent 的 SDK，接入本地 OpenAI 兼容服务器**

面向 Rust 开发者的 Agent 构建 SDK，统一封装 OpenAI chat completions 与 Anthropic messages 两种协议（按 endpoint 选择），支持 SSE 流式输出、工具调用聚合与自动执行、生命周期 hooks、重试逻辑与 FinishReason 终止原因上报。可连接 LM Studio、Ollama、llama.cpp、vLLM 等本地服务器，也可指向云端厂商；本地运行数据不出机器且无 API 成本。通过 crates.io 引入依赖或 git clone 后 cargo build 开发。声明仅支持这两种协议，Bedrock、Vertex 等 SDK 专属 API 不在支持范围。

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

- 双协议统一 API：OpenAI chat completions 与 Anthropic messages 按 endpoint 选择
- SSE 流式跨 HTTP 传输块边界缓冲，stream 无 finish_reason 结束时内容不丢弃
- 工具调用的构建器定义、聚合与自动执行
- 每个流以唯一的 Finish 事件上报终止原因（Length/Stop/Unspecified）

## 适用场景

- 在本地 LM Studio/Ollama 服务器上构建无数据外传的 AI Agent
- 为 git 提交生成有意义的提交信息
- 构建代码审查、数据分析、研究助手类 Agent
- 用 Rust 类型安全构建器定义工具函数调用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Build AI agents in Rust, over OpenAI chat completions or Anthropic messages
> L24: Open Agent SDK (Rust) provides a clean, streaming API for working with local and cloud model servers over two wire 

## 星数曲线

```mermaid
xychart-beta
    title "slb350/open-agent-sdk-rust 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-26 26 → 2026-12-25 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0e004878ff7b` · [字段定义](../../DATASET.md)*
