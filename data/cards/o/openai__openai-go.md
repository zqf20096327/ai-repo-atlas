# openai/openai-go

⭐ 3,571 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**OpenAI 官方 Go SDK：在 Go 应用中调用 OpenAI API**

OpenAI 官方维护的 Go 语言库，通过封装 OpenAI REST API 供 Go 应用调用。支持 Responses API 生成文本、多轮对话、流式输出、工具调用与结构化输出，并提供 Responses WebSocket 长连接（支持 lanes、恢复与压缩）和 Realtime WebSocket 会话。要求 Go 1.26 或更高版本，通过 go get 安装，完整 API 列表见 api.md。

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

- 封装 OpenAI REST API，提供 Responses API 文本生成
- 支持流式输出、工具调用与结构化输出
- 提供 Responses WebSockets 长连接（lanes 路由、错误恢复、服务端压缩）
- 支持 Realtime WebSocket 会话

## 适用场景

- 在 Go 服务端应用中接入 OpenAI 模型生成文本
- 构建需要流式输出与多轮对话的应用
- 实现工具调用与 JSON 结构化输出
- 建立长连接的实时交互会话

## 场景标签

 · 领域:开发者工具/LLM SDK

## 证据(README 行号)

> L1: # OpenAI Go API Library
> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L47: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3538 --> 3574
    line [3541, 3542, 3544, 3545, 3547, 3549, 3554, 3556, 3557, 3558, 3557, 3558, 3561, 3562, 3563, 3566, 3565, 3569, 3570, 3571, 3571]
```

2026-11-19 3,541 → 2026-12-18 3,571（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6cddc3a6f9f0` · [字段定义](../../DATASET.md)*
