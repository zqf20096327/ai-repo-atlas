# openai/openai-ruby

⭐ 484 · Ruby · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**面向 Ruby 开发者的 OpenAI API 官方 SDK**

OpenAI 官方 Ruby 库，从 Ruby 3.3.0+ 应用访问 OpenAI REST API。提供 Yard/RBS/RBI 类型与文档注释，默认以标准库 net/http 作传输层并经 connection_pool 做连接池。支持 SSE 流式响应、Responses API 函数调用、Agents 会话（beta）、Realtime/Responses WebSocket（需可选 async-websocket）、自动分页、文件上传与轮询、向量存储批处理，以及自定义 HTTP 客户端与 mTLS 配置。通过 Bundler/Gemfile 安装。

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

- 访问 OpenAI REST API，提供 Yard/RBS/RBI 类型定义与 Sorbet 支持
- 支持 SSE 流式响应、自动分页、文件上传与处理轮询助手
- 支持 Realtime 与 Responses WebSocket、Agents 会话与结构化输出解析（beta）
- 支持自定义 HTTP 客户端注入与 mTLS 端点配置

## 适用场景

- 在 Ruby 应用中调用 OpenAI API 生成文本或转录音频
- 为 Ruby 服务端构建流式对话与语音会话
- 批量上传文件并摄入向量存储
- 需要自定义传输层或 mTLS 的企业 Ruby 项目接入 OpenAI API

## 场景标签

 · 领域:开发者工具/LLM API 接入

## 证据(README 行号)

> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It ships
> L41: Use the Responses API to define function tools, run the requested calls, and pass

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 470 --> 485
    line [471, 475, 476, 475, 476, 477, 478, 479, 480, 481, 482, 484]
```

2026-11-07 471 → 2026-12-07 484（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4306d810ade4` · [字段定义](../../DATASET.md)*
