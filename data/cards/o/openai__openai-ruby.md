# openai/openai-ruby

⭐ 489 · Ruby · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**面向 Ruby 开发者的 OpenAI REST API 官方 SDK**

OpenAI 官方 Ruby 库，供 Ruby 3.3.0+ 应用访问 OpenAI REST API。提供 Responses API 调用、SSE 流式响应、function calling、Realtime/Responses WebSocket 会话、自动分页、文件上传与轮询、向量存储批量摄取等封装；含 YARD 文档、RBS 签名与 Sorbet RBI 定义，默认以标准库 net/http 作为传输层并支持自定义 HTTP 客户端与 mTLS。通过 Bundler 以 gem 形式安装。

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

- 官方 OpenAI REST API 的 Ruby 封装，含类型签名与 YARD 文档
- 支持 SSE 流式响应、function calling 与 Agents 结构化输出解析
- Realtime/Responses WebSocket 会话与 WebRTC/SIP 旁路控制
- 自动分页、文件轮询、批量上传与自定义 HTTP 客户端/mTLS

## 适用场景

- 在 Ruby 应用中调用 OpenAI 模型与 Responses API
- 构建带 function calling 或结构化输出的 Agent 工作流
- 服务端接入 Realtime 语音与转写会话
- 批量上传文件并等待处理、摄取向量存储

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: # OpenAI Ruby API library
> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It inclu

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 477 --> 490
    line [478, 479, 480, 481, 482, 484, 483, 484, 485, 486, 488, 489, 489]
```

2026-11-24 478 → 2026-12-23 489（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ac0a09662792` · [字段定义](../../DATASET.md)*
