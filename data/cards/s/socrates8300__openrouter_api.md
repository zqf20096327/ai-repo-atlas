# socrates8300/openrouter_api

⭐ 34 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/socrates8300/openrouter_api) · 个人维护

**OpenRouter API 的 Rust 客户端库，覆盖聊天补全与 MCP**

一个 Rust 编写的 OpenRouter API 客户端库：通过 type-state builder 在编译期校验配置，支持聊天/文本补全、流式输出、工具调用、结构化输出、多模态（音频/PDF）、provider 偏好与路由、Analytics/Guardrails/Providers/Models 等 API，并内置基于 Streamable HTTP 的 MCP 客户端实现。安全机制包括 API key 内存清零、错误信息脱敏、响应体大小上限与指数退避重试。面向需要在 Rust 项目中接入 OpenRouter 的开发者，通过 cargo 安装，要求 Rust 1.85 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- type-state builder 编译期配置校验
- 覆盖 OpenRouter 聊天/补全/工具调用/结构化输出/多模态接口
- 内置 MCP 客户端（Streamable HTTP，支持 tools/resources/prompts）
- API key 内存清零、错误脱敏、响应大小上限等安全设计

## 适用场景

- 在 Rust 应用中接入 OpenRouter 的聊天补全与流式输出
- 需要 MCP 协议客户端连接 MCP 服务器
- 管理 OpenRouter provider 偏好、路由与用量统计

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L3: A production-ready Rust client for the OpenRouter API with comprehensive security, ergonomic design, and extensive t
> L44: ### 📡 **Model Context Protocol (MCP)**

## 星数曲线

```mermaid
xychart-beta
    title "socrates8300/openrouter_api 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-25 34 → 2026-12-24 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `de68494914be` · [字段定义](../../DATASET.md)*
