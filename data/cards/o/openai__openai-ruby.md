# openai/openai-ruby

⭐ 487 · Ruby · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**面向 Ruby 开发者的 OpenAI API 官方 SDK**

OpenAI 官方 Ruby 语言库，供 Ruby 3.3.0+ 应用访问 OpenAI REST API。通过 Bundler 安装为 gem，提供 YARD 文档、RBS（Steep）与 RBI（Sorbet）类型定义，默认以标准库 net/http 作传输层并经 connection_pool 管理连接。支持 SSE 流式响应、Responses API 函数调用、Agents 会话与结构化输出（beta）、Realtime/Responses WebSocket 会话、自动分页、文件上传与轮询、向量库批量摄取，并可注入自定义 HTTP 客户端及配置 mTLS。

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

- SSE 流式响应与 Responses API 函数调用
- Realtime 与 Responses 的 WebSocket 会话（可选 async-websocket gem）
- 自动分页、文件上传/轮询助手与向量库批量摄取
- 可注入自定义 HTTP 客户端，支持 mTLS 与重试策略配置

## 适用场景

- 在 Rails/Ruby 应用中接入 OpenAI API 调用模型
- 用流式响应构建对话或生成类功能
- 通过 Realtime WebSocket 做语音或 WebRTC 场景开发
- 批量上传文件并摄取到向量存储

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L1: # OpenAI Ruby API library
> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It inclu

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 479 --> 490
    line [480, 481, 482, 484, 483, 484, 485, 486, 488, 489, 486, 487, 487]
```

2026-12-01 480 → 2026-12-31 487（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `adb5e5419c57` · [字段定义](../../DATASET.md)*
