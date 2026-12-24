# openai/openai-ruby

⭐ 486 · Ruby · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**OpenAI API 的官方 Ruby SDK，供 Ruby 应用调用**

OpenAI 官方发布的 Ruby SDK，供 Ruby 3.3.0+ 应用访问 OpenAI REST API。提供 Responses API 调用、SSE 流式响应、函数调用、分页迭代、文件上传与轮询辅助、向量存储摄取、Realtime/Responses WebSocket 会话、Agent 会话（beta）与结构化输出解析等封装。带 YARD 文档、RBS/RBI 类型定义；HTTP 传输使用标准库 net/http，可注入自定义 HTTP 客户端并支持 mTLS。通过 Bundler 安装 gem 使用。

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

- 提供 Responses API、流式响应、函数调用与分页迭代封装
- 支持 Realtime 与 Responses 的 WebSocket 会话（需可选 async-websocket gem）
- 文件上传、处理轮询与向量存储批量摄取辅助
- 可自定义 HTTP 客户端并支持 mTLS；含 RBS/RBI 类型定义

## 适用场景

- 在 Ruby 应用中接入 OpenAI API 做文本生成
- 实现流式输出与函数调用工作流
- 处理文件上传、转写与向量存储批量摄取
- 搭建 Realtime 语音或 WebRTC 侧带控制会话

## 场景标签

 · 领域:LLM 基础设施/官方 SDK

## 证据(README 行号)

> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It inclu
> L119: By default the SDK uses the client's API base URL. When you supply

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 477 --> 490
    line [478, 479, 480, 481, 482, 484, 483, 484, 485, 486, 488, 489, 486]
```

2026-11-25 478 → 2026-12-24 486（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `067d0252f45d` · [字段定义](../../DATASET.md)*
