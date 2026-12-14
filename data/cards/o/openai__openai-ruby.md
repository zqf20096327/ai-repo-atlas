# openai/openai-ruby

⭐ 486 · Ruby · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**OpenAI API 官方 Ruby SDK：在 Ruby 应用中调用 OpenAI 服务**

OpenAI 官方维护的 Ruby 库，供 Ruby 3.3.0+ 应用访问 OpenAI REST API，基于标准库 net/http 传输并提供连接池。覆盖 Responses API 流式输出、函数调用、Agents 会话（beta）、Realtime/Responses WebSocket、自动分页、文件上传与轮询、向量库批量摄入、自定义 HTTP 客户端与 mTLS 配置。附带 YARD 文档、RBS 与 RBI 类型定义，通过 Bundler 安装。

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

- SSE 流式响应与块级 WebSocket Realtime/Responses 会话
- Agents 会话（beta）：结构化输出解析与最终结果收集
- 自动分页迭代器与文件处理轮询助手
- 可注入自定义 HTTP 客户端，支持 mTLS 端点配置

## 适用场景

- 在 Ruby 服务端集成 OpenAI 生成与函数调用能力
- 构建语音/实时对话场景的 WebSocket 客户端
- 批量上传文件并等待处理完成做向量库入库
- 企业内网通过 mTLS 与自定义端点访问 API

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It inclu
> L15: To use this gem, install via Bundler by adding the following to your application's `Gemfile`:

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 14 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 474 --> 486
    line [476, 475, 476, 477, 478, 479, 480, 481, 482, 484, 483, 484, 485, 485]
```

2026-11-15 476 → 2026-12-14 485（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `311cc58147f8` · [字段定义](../../DATASET.md)*
