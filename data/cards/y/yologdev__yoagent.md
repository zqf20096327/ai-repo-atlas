# yologdev/yoagent

⭐ 392 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yologdev/yoagent) · [官网](https://yologdev.github.io/yoagent/) · 组织维护 · 中文 README

**Rust 的 agent 循环库：接入 7 种 LLM 协议，运行工具直至完成**

面向 Rust 开发者的 agent 循环库：封装提示、上下文、LLM 流式输出、工具调用、结束判定与限额的通用循环，提供 Extension 插件契约（工具策略、脱敏、预算、子代理）、树状会话历史、GASP 运行录制与离线可测试性。原生实现 7 种 wire 协议（Anthropic、OpenAI Completions/Responses、Azure、Gemini、Vertex、Bedrock），可编译为 wasm32 运行于 Cloudflare Worker。不含向量库与编排层，RAG/编排场景引导使用 rig 或 swiftide。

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

- 7 种原生 wire 协议接入 20+ 提供商，保留提供商特性（thinking 预算、prompt-cache 断点）
- Extension 单一插件契约：修改/拒绝工具调用、脱敏、子代理策略，hook fail closed
- 会话历史为树状结构，支持分叉、检查点与重放；运行可录制为 git 事件日志
- 可编译为 wasm32，最小 Worker 约 330 KiB gzipped，支持 Cloudflare Workers 与任意语言插件

## 适用场景

- 用 Rust 构建带工具调用的 coding agent（内置 cli 示例含文件读写、shell、搜索）
- 在 Cloudflare Worker 中部署低启动开销的 agent 服务
- 为 agent 运行配置工具策略、脱敏与预算等宿主级管控
- 通过 MockProvider 在无网络无 key 环境离线测试 agent 循环

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The agent loop for Rust.** Stream from any LLM protocol, run tools and extensions, loop until done.
> L14: A loop library, not an agent: it powers yoyo, a coding agent evolving its own source since March 2026. Your agent s
> L101: - **7 native wire protocols**, not one OpenAI-compat shim with adapters bolted on. Anthropic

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e162379c44c2` · [字段定义](../../DATASET.md)*
