# openai/openai-ruby

⭐ 486 · Ruby · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**Ruby 开发者接入 OpenAI API 的官方 SDK**

OpenAI 官方 Ruby 库，供 Ruby 3.3.0+ 应用访问 OpenAI REST API。提供 Responses 流式输出（SSE）、函数调用、Agents beta 会话、Realtime/Responses WebSocket 会话、自动分页、文件上传与向量存储摄入轮询等能力；传输层使用标准库 net/http 并经 connection_pool 管理连接，支持自定义 HTTP 客户端注入与 mTLS 端点。含 YARD 文档、RBS/RBI 类型定义。通过 Bundler/Gemfile 安装 gem 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSE 流式响应与函数调用（Responses API）
- Realtime 与 Responses 的 WebSocket 会话（可选 async-websocket gem）
- 文件上传、处理轮询与向量存储批量摄入助手
- 自定义 HTTP 客户端契约与 mTLS 配置

## 适用场景

- 在 Ruby/Rails 应用中调用 OpenAI 模型生成内容
- 构建 Realtime 语音/转写/WebRTC 侧带控制会话
- 批量上传文件并摄入向量存储
- 需要 mTLS 或自定义传输层的企业接入

## 场景标签

 · 领域:LLM 基础设施/官方 SDK

## 证据(README 行号)

> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It inclu
> L13: ## Installation
> L15: To use this gem, install via Bundler by adding the following to your application's `Gemfile`:

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 477 --> 490
    line [478, 479, 480, 481, 482, 484, 483, 484, 485, 486, 488, 489, 486, 486]
```

2026-11-26 478 → 2026-12-25 486（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c255fc8e7be2` · [字段定义](../../DATASET.md)*
