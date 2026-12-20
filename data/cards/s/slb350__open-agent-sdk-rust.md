# slb350/open-agent-sdk-rust

⭐ 26 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/slb350/open-agent-sdk-rust) · 个人维护

**Rust SDK：基于本地/云端 OpenAI 兼容服务器构建 AI agent**

提供统一的流式 API，通过 OpenAI chat completions 与 Anthropic messages 两种协议连接本地与云端模型服务器，按 endpoint 选择协议。支持跨传输边界的 SSE 流式、工具调用聚合、生命周期 hooks、自动工具执行与重试逻辑；每个流以 FinishReason 结束以区分截断/正常结束。面向 Rust 开发者构建文案编辑、commit 生成、代码评审等 agent。通过 crates.io 分发，开发可 git clone 后 cargo build。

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

- 两种线路协议（OpenAI chat completions / Anthropic messages）按 endpoint 选择
- SSE 流式跨 HTTP 分块缓冲，处理 llama.cpp/vLLM 等不发 finish_reason 的情况
- 工具调用聚合、自动工具执行、生命周期 hooks 与重试逻辑
- reasoning 侧通道解析（DeepSeek/OpenRouter），可选透出

## 适用场景

- 在本地 LM Studio/Ollama 模型上构建 Rust agent，数据不出机器
- 同一套代码在本地端点与 OpenAI/Anthropic 等云端之间切换
- 需要工具函数调用与多轮对话的 Rust 应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: Open Agent SDK (Rust) provides a clean, streaming API for working with local and cloud model servers over two wire 
> L38: ## Supported Providers
> L3: > Build AI agents in Rust, over OpenAI chat completions or Anthropic messages

## 星数曲线

```mermaid
xychart-beta
    title "slb350/open-agent-sdk-rust 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-20"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-21 25 → 2026-12-20 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1042e9a1978d` · [字段定义](../../DATASET.md)*
