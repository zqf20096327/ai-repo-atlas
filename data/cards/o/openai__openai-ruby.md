# openai/openai-ruby

⭐ 488 · Ruby · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**OpenAI API 官方 Ruby SDK，供 Ruby 应用接入**

OpenAI 官方发布的 Ruby 库，让 Ruby 3.3.0+ 应用便捷访问 OpenAI REST API。覆盖 Responses API、流式响应（SSE）、函数调用、Agents beta（会话访问程序、最终输出收集、结构化解析、托管文件与工件）、Realtime/Responses WebSocket、自动分页、文件上传与轮询、向量库批量摄取，并支持自定义 HTTP 客户端与 mTLS。通过 Bundler/Gemfile 安装，HTTP 传输基于标准库 net/http 加 connection_pool 连接池，需 FFmpeg 才能使用本地音频辅助功能。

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

- 官方 Ruby SDK，含 YARD 文档、RBS（Steep）与 RBI（Sorbet）类型定义
- 支持 SSE 流式响应、函数调用与 Agents beta 结构化输出解析
- 支持 Realtime 与 Responses 的 WebSocket 会话（可选 async-websocket gem）
- 提供自动分页、文件上传轮询助手与自定义 HTTP 客户端/mTLS 配置

## 适用场景

- 在 Ruby/Rails 后端中调用 OpenAI 生成文本与处理转录
- 构建使用 WebSocket 的实时语音或持久响应应用
- 用轮询助手管理文件处理与向量库批量摄取

## 场景标签

 · 领域:AI 生态/SDK

## 证据(README 行号)

> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It inclu
> L132: optional `async-websocket` gem for WebSocket connections, then use

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 474 --> 489
    line [475, 476, 477, 478, 479, 480, 481, 482, 484, 483, 484, 485, 486, 488]
```

2026-11-17 475 → 2026-12-16 488（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `36a81963edc7` · [字段定义](../../DATASET.md)*
