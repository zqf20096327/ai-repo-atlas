# openai/openai-ruby

⭐ 489 · Ruby · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**OpenAI 官方 Ruby SDK：在 Ruby 应用中接入 OpenAI REST API**

OpenAI 官方维护的 Ruby 客户端库，供 Ruby 3.3.0+ 应用访问 OpenAI REST API。提供 Responses API、流式 SSE、函数调用、Realtime/Responses WebSocket 会话、自动分页、文件上传与轮询、向量化存储批量摄取、自定义 HTTP 客户端与 mTLS 等能力。附带 YARD 文档、RBS 与 RBI 类型定义，通过 Bundler/Gemfile 安装。部分功能（Agents 会话、mTLS）处于 beta，WebSocket 需可选安装 async-websocket gem。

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

- 支持 SSE 流式响应与函数调用（Responses API）
- 提供 Realtime 与 Responses 的块级作用域 WebSocket 会话
- 文件上传、处理轮询与向量存储批量摄取助手
- 可注入自定义 HTTP 客户端，支持 mTLS 与连接池

## 适用场景

- 在 Ruby/Rails 应用中调用 OpenAI 模型生成文本
- 构建基于 WebSocket 的实时语音或转录交互
- 批量上传文件并摄取到向量存储
- 在企业环境中通过 mTLS 接入 OpenAI API

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: # OpenAI Ruby API library
> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It inclu

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 475 --> 490
    line [476, 477, 478, 479, 480, 481, 482, 484, 483, 484, 485, 486, 488, 489, 489]
```

2026-11-20 476 → 2026-12-19 489（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `da1fc407be30` · [字段定义](../../DATASET.md)*
