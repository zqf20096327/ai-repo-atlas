# slb350/open-agent-sdk-rust

⭐ 26 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/slb350/open-agent-sdk-rust) · 个人维护

**用 Rust 构建 AI Agent 的 SDK，面向本地 OpenAI 兼容服务器**

提供 Rust 语言的 Agent 构建库，统一封装 OpenAI chat completions 与 Anthropic messages 两种协议，按端点选择。支持 SSE 流式输出（跨 HTTP chunk 边界缓冲）、工具调用聚合与自动执行、生命周期钩子、FinishReason 判定与重试逻辑。README 给出各版本升级说明，记录了 0.7 至 0.11 的破坏性变更。安装走 crates.io，开发可 git clone 后 cargo build。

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

- 双协议支持：OpenAI chat completions 与 Anthropic messages，按端点选择
- SSE 流式输出，容忍 llama.cpp/vLLM 等不发 finish_reason 的服务器
- 工具调用聚合、自动工具执行与生命周期钩子
- 每个流以 StreamEvent::Finish 结束并携带 FinishReason

## 适用场景

- 在本地 LM Studio/Ollama 服务器上用 Rust 构建 Agent
- 编写调用本地模型的代码审查或数据分析助手
- 接入 OpenAI/Anthropic/Moonshot 等云端 API 并流式解析响应

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Build AI agents in Rust, over OpenAI chat completions or Anthropic messages
> L24: Open Agent SDK (Rust) provides a clean, streaming API for working with local and cloud model servers over two wire 

## 星数曲线

```mermaid
xychart-beta
    title "slb350/open-agent-sdk-rust 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-04 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `af6613bc593c` · [字段定义](../../DATASET.md)*
