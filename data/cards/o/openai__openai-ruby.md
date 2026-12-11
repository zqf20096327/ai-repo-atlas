# openai/openai-ruby

⭐ 484 · Ruby · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/openai/openai-ruby) · 组织维护

**供 Ruby 开发者接入 OpenAI REST API 的官方 SDK**

OpenAI 官方 Ruby 库，在 Ruby 3.3.0+ 应用中访问 OpenAI REST API：覆盖 Responses API、流式输出（SSE）、函数调用、Agents 会话（beta）、Realtime/Responses WebSocket、分页迭代、文件上传与向量库轮询等接口。默认使用标准库 net/http 作为传输层，支持自定义 HTTP 客户端与 mTLS。安装方式为在 Gemfile 中通过 Bundler 添加 gem 依赖。提供 YARD 文档、RBS 与 RBI 类型定义。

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

- 访问 OpenAI REST API 的官方 Ruby SDK
- SSE 流式响应与函数调用支持
- Realtime 与 Responses 的 WebSocket 会话
- 自动分页迭代、文件上传与轮询助手

## 适用场景

- 在 Ruby 项目中调用 OpenAI 模型生成内容
- 构建流式输出与函数调用的对话应用
- 通过 Realtime WebSocket 实现语音与转写功能
- 批量上传文件并等待向量库处理完成

## 场景标签

 · 领域:LLM 基础设施/客户端库

## 证据(README 行号)

> L1: # OpenAI Ruby API library
> L3: The OpenAI Ruby library provides convenient access to the OpenAI REST API from any Ruby 3.3.0+ application. It inclu

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-ruby 星数(近 14 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 474 --> 485
    line [475, 476, 475, 476, 477, 478, 479, 480, 481, 482, 484, 483, 484, 484]
```

2026-11-12 475 → 2026-12-11 484（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a033a6741bd9` · [字段定义](../../DATASET.md)*
