# openai/openai-ruby

⭐ 482 · Ruby · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**Ruby 开发者接入 OpenAI REST API 的官方 SDK**

OpenAI 官方维护的 Ruby 库（Ruby 3.3.0+），通过 Bundler gem 安装，为 Ruby 应用提供对 OpenAI REST API 的类型化访问：Responses/Realtime WebSocket 会话、SSE 流式响应、function calling、Agents 会话（beta）、自动分页迭代器、文件上传与向量库轮询助手，以及自定义 HTTP 客户端与 mTLS 配置。传输层默认使用标准库 net/http 与 connection_pool，可选 async-websocket gem 启用 WebSocket。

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

- 支持 SSE 流式响应与 Realtime/Responses WebSocket 会话
- 支持 function calling 与类型化 Agents 结构化输出（beta）
- 提供自动分页迭代器、文件上传轮询与向量库批量摄取助手
- 支持自定义 HTTP 客户端与 mTLS 端点配置

## 适用场景

- 在 Rails/Sinatra 应用中调用 OpenAI 模型与 Responses API
- 构建服务端实时语音或转写应用（Realtime WebSocket）
- 批量上传文件并摄取到向量存储

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L1: # OpenAI Ruby API library
> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It ships

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 470 --> 483
    line [472, 471, 475, 476, 475, 476, 477, 478, 479, 480, 481, 482]
```

2026-11-02 472 → 2026-12-05 482（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fdef7feb214d` · [字段定义](../../DATASET.md)*
