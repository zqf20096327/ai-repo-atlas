# yologdev/yoagent

⭐ 382 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yologdev/yoagent) · [官网](https://yologdev.github.io/yoagent/) · 组织维护 · 中文 README

**Rust 的 agent 循环库：流式调用 7 种 LLM 协议并循环执行工具**

一个 Rust crate，将 agent 的核心循环——流式请求、工具调用、门控决策、结束判定、限制与重试——写成可复用的无状态函数，并以 Extension 契约在输入、模型调用、工具执行、最终回答各环节插入策略。原生实现 7 种线上协议（Anthropic Messages、OpenAI Completions/Responses、Azure、Gemini、Vertex、Bedrock），支持子 agent、会话树分叉、成本统计与 GASP 运行录制，可编译到 wasm32 运行于 Cloudflare Worker。以 cargo 依赖安装，附 22 个可运行示例，其中多个无需 API key（本地模型）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 种原生线上协议（Anthropic/OpenAI/Azure/Gemini/Vertex/Bedrock 等），保留协议特有特性
- Extension 单一插件契约：输入检查、工具允许/修改/拒绝、结果脱敏、最终回答检查
- 会话历史为树结构，支持分叉、检查点与重放；可用 MockProvider 离线测试整个循环
- 同一代码库构建原生二进制与 wasm32（Cloudflare Worker，示例约 330 KiB gzipped）

## 适用场景

- 在 Rust 中构建需要调用工具的多轮 agent
- 为 agent 工具调用实现统一的门控与策略层
- 将 agent 部署到 Cloudflare Worker 等边缘环境
- 用本地模型（如 Ollama）无 key 快速试用 coding agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The agent loop for Rust.** Stream from any LLM protocol, run tools and extensions, loop until done.
> L83: test, and keeps one rule for what goes in: **does every agent need it, the same way?** Anything
> L101: - **7 native wire protocols**, not one OpenAI-compat shim with adapters bolted on. Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "yologdev/yoagent 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 364 --> 383
    line [366, 365, 369, 371, 372, 373, 374, 375, 376, 377, 379, 380, 381, 380, 381, 380, 382, 382]
```

2026-11-02 366 → 2026-12-05 382（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5236dce18ba5` · [字段定义](../../DATASET.md)*
