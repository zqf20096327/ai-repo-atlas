# openai/openai-go

⭐ 3,573 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**供 Go 开发者访问 OpenAI REST API 的官方 SDK**

OpenAI 官方 Go 语言 SDK，封装 OpenAI REST API 的调用。提供 Responses API（文本生成、多轮对话、流式输出、工具调用、结构化输出）、Conversations 会话管理、Responses WebSockets 连接（lane 机制、恢复与重连、压缩续链）以及 Realtime WebSockets 会话。安装通过 go get 引入，要求 Go 1.26 及以上版本，旧 Go 版本需固定旧 SDK 版本。维护者为 OpenAI 公司。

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

- Responses API：文本生成、多轮对话、流式输出、工具调用、结构化输出
- Responses WebSockets：lane 路由、断线恢复、压缩续链
- Realtime WebSockets 会话支持
- 提供完整 API 参考文档（api.md）

## 适用场景

- 在 Go 应用中调用 OpenAI 模型生成文本
- 构建带工具调用与结构化输出的 Agent 应用
- 通过 WebSocket 维持长连接的多轮对话服务

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L47: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3543 --> 3575
    line [3545, 3547, 3549, 3554, 3556, 3557, 3558, 3557, 3558, 3561, 3562, 3563, 3566, 3565, 3569, 3570, 3571, 3569, 3572, 3573]
```

2026-11-24 3,545 → 2026-12-23 3,573（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f131a05b0e05` · [字段定义](../../DATASET.md)*
