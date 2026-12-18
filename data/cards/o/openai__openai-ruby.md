# openai/openai-ruby

⭐ 489 · Ruby · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**为 Ruby 3.3+ 应用提供 OpenAI REST API 的官方 SDK**

OpenAI 官方 Ruby 库，封装 REST API 调用：支持流式响应（SSE）、函数调用、Realtime 与 Responses 的 WebSocket 会话、自动分页、文件上传与向量库轮询、Agents 会话（beta）与结构化输出解析。传输层基于标准库 net/http，提供 YARD 文档、RBS/Sorbet 类型定义，可自定义 HTTP 客户端并支持 mTLS。需 Ruby 3.3.0+，通过 Bundler 安装。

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

- SSE 流式响应与自动分页（auto_paging_each）
- Realtime 与 Responses 的 WebSocket 会话（可选 async-websocket gem）
- Agents 会话接入、结构化输出解析与文件/向量库轮询助手
- 可注入自定义 HTTP 客户端并支持 mTLS

## 适用场景

- 在 Ruby 应用中调用 OpenAI 模型生成文本
- 构建语音/实时对话场景的 WebSocket 集成
- 批量上传文件并轮询向量库处理状态
- 企业内网通过 mTLS 接入 API

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It inclu
> L13: ## Installation
> L30: ### Streaming

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 475 --> 490
    line [476, 477, 478, 479, 480, 481, 482, 484, 483, 484, 485, 486, 488, 489]
```

2026-11-19 476 → 2026-12-18 489（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fdcbf5811958` · [字段定义](../../DATASET.md)*
