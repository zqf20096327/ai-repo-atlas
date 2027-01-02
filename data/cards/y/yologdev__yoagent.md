# yologdev/yoagent

⭐ 394 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yologdev/yoagent) · [官网](https://yologdev.github.io/yoagent/) · 组织维护 · 中文 README

**Rust 的 agent 循环库：流式接入 7 种 LLM 协议，执行工具循环至完成**

面向 Rust 开发者的 agent 循环库，提供 prompt→LLM 流→工具调用→完成检查的可复用循环，支持 7 种原生协议（Anthropic、OpenAI 系、Azure、Gemini、Vertex、Bedrock）、Extension 插件契约、树状会话历史、子 agent 与离线测试（MockProvider）。以 cargo crate 发布，可编译为 wasm32 运行于 Cloudflare Worker。内置工具含 bash、文件读写、搜索、MCP。附带 22 个示例，其中 cli 示例构成一个小型编码 agent。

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

- 7 种原生 wire 协议实现，达 20+ 提供商
- Extension 契约：工具调用可检查、修改、拒绝，fail-closed 钩子
- 树状 Session 支持 fork、checkpoint、seek，运行可录制为 GASP 事件日志
- 可编译为 wasm32，运行于 Cloudflare Worker

## 适用场景

- 在 Rust 项目中构建带工具调用的 agent
- 用 MockProvider 离线测试 agent 的中断与转向路径
- 把 agent 部署到 Cloudflare Worker 等边缘环境
- 运行本地模型驱动的小型编码 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The agent loop for Rust.** Stream from any LLM protocol, run tools and extensions, loop until done.
> L101: - **7 native wire protocols**, not one OpenAI-compat shim with adapters bolted on. Anthropic
> L87: So it ships **no** vector stores, embedding pipelines, or task-graph layer — if your problem is

## 星数曲线

```mermaid
xychart-beta
    title "yologdev/yoagent 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 381 --> 393
    line [382, 385, 387, 388, 389, 391, 392, 392]
```

2026-12-04 382 → 2027-01-02 392（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `61a7fe851770` · [字段定义](../../DATASET.md)*
