# openai/openai-ruby

⭐ 482 · Ruby · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**OpenAI 官方 Ruby SDK：在 Ruby 应用中访问 OpenAI API**

OpenAI API 的官方 Ruby 库，面向 Ruby 3.3.0+ 应用，封装 REST API 访问并附带 Yard/RBS/RBI 类型定义。功能覆盖流式响应（SSE）、函数调用、Agents 会话（beta）、Realtime 与 Responses WebSocket、自动分页、文件上传与轮询、向量存储批量摄取，支持自定义 HTTP 客户端与 mTLS。HTTP 传输使用标准库 net/http 加 connection_pool，WebSocket 需可选安装 async-websocket gem。通过 Bundler/Gemfile 安装。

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

- SSE 流式响应与自动分页迭代器
- Agents 会话流式输出与结构化 typed 解析（beta）
- Realtime/Responses WebSocket 会话，async-websocket 为可选依赖
- 自定义 HTTP 客户端契约与 mTLS 端点配置

## 适用场景

- 在 Ruby/Rails 应用中集成 OpenAI 模型调用
- 构建流式对话或语音实时交互服务
- 批量上传文件并轮询向量存储摄取状态
- 需要 mTLS 或自定义传输层的企业接入

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It ships
> L13: To use this gem, install via Bundler by adding the following to your application's `Gemfile`:

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 470 --> 483
    line [471, 475, 476, 475, 476, 477, 478, 479, 480, 481, 482, 482]
```

2026-11-06 471 → 2026-12-06 482（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `756b9df61263` · [字段定义](../../DATASET.md)*
