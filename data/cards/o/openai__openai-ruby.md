# openai/openai-ruby

⭐ 489 · Ruby · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**面向 Ruby 开发者的 OpenAI REST API 官方 SDK**

OpenAI 官方 Ruby 库，为 Ruby 3.3.0+ 应用提供对 OpenAI REST API 的便捷访问，基于标准库 net/http 作为传输层并通过 connection_pool 管理连接池。支持流式响应（SSE）、函数调用、Agents 会话与结构化输出解析、Realtime/Responses WebSocket 会话、自动分页、文件上传与向量库轮询助手，并提供自定义 HTTP 客户端与 mTLS 接入方式。附带 YARD 文档、RBS 与 RBI 类型定义。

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

- 支持 SSE 流式响应与 WebSocket 的 Realtime/Responses 会话
- Agents 会话：结构化输出解析、托管文件与轮询助手
- 自定义 HTTP 客户端契约与 mTLS 端点支持
- 提供 YARD 文档、RBS（Steep）与 RBI（Sorbet）类型定义

## 适用场景

- 在 Ruby 应用中接入 OpenAI API 生成文本或转录
- 构建基于 Responses API 的函数调用工作流
- 通过 Realtime WebSocket 实现语音/实时会话
- 批量上传文件并轮询向量库入库状态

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4144f708a7cd` · [字段定义](../../DATASET.md)*
