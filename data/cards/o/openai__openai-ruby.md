# openai/openai-ruby

⭐ 489 · Ruby · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**Ruby 开发者接入 OpenAI REST API 的官方 SDK**

OpenAI 官方 Ruby 库，供 Ruby 3.3.0+ 应用访问 OpenAI REST API。提供流式响应（SSE）、函数调用、Agents 会话与结构化输出解析、Realtime/Responses WebSocket、自动分页迭代器、文件上传与轮询助手、批量文件上传、自定义 HTTP 客户端与 mTLS 支持。传输层使用标准库 net/http 并通过 connection_pool 做连接池；WebSocket 需可选安装 async-websocket gem。附带 YARD 文档、RBS 与 RBI 类型定义，通过 Bundler/Gemfile 安装。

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

- 流式响应（SSE）与 Realtime/Responses WebSocket 会话
- Agents 会话（beta）：最终输出收集与结构化输出解析
- 自动分页迭代器与文件上传/轮询/批量上传助手
- 可注入自定义 HTTP 客户端并支持 mTLS

## 适用场景

- 在 Ruby 应用中调用 OpenAI 模型生成文本与转录
- 为 Ruby 后端接入语音 Realtime 与 WebRTC 通话
- 批量上传文件并写入向量存储
- 需要 mTLS 的企业环境接入 OpenAI API

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: # OpenAI Ruby API library
> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It inclu

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 474 --> 489
    line [475, 476, 477, 478, 479, 480, 481, 482, 484, 483, 484, 485, 486, 488, 488]
```

2026-11-18 475 → 2026-12-17 488（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `09c1fb20718c` · [字段定义](../../DATASET.md)*
