# openai/openai-ruby

⭐ 481 · Ruby · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**OpenAI 官方 Ruby SDK：在 Ruby 应用中接入 OpenAI REST API**

OpenAI 官方发布的 Ruby 库，提供对 OpenAI REST API 的类型化访问，支持 Ruby 3.3.0+，通过 Bundler 安装。核心机制：基于 net/http 与连接池的传输层、SSE 流式响应、Chat Completions 工具自动运行器（run_tools，含工具校验与 max_rounds 限制）、Agents 会话（beta）的结构化输出解析、Realtime/Responses WebSocket 会话、自动分页迭代器、文件上传与向量化存储轮询助手、自定义 HTTP 客户端与 mTLS 支持。文档发布于 RubyDoc。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSE 流式响应与 Realtime/Responses WebSocket 会话支持
- Chat Completions 工具自动运行器（回调执行、批次校验、max_rounds）
- Agents 会话（beta）的最终输出收集与结构化解析
- 自动分页、文件轮询、批量上传与自定义 HTTP 客户端/mTLS

## 适用场景

- 在 Ruby 后端应用中调用 OpenAI 模型生成文本
- 为 Ruby 应用添加流式对话或工具调用能力
- 构建实时语音/转录场景的服务端集成
- 批量上传文件并轮询向量存储处理状态

## 场景标签

 · 领域:LLM 基础设施/API SDK

## 证据(README 行号)

> L1: # OpenAI Ruby API library
> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It ships

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 470 --> 482
    line [472, 471, 475, 476, 475, 476, 477, 478, 479, 480, 481, 481]
```

2026-11-01 472 → 2026-12-04 481（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ae8e4b01ad7b` · [字段定义](../../DATASET.md)*
