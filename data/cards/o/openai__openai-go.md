# openai/openai-go

⭐ 3,575 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**OpenAI 官方 Go SDK：在 Go 应用中接入 OpenAI REST API**

OpenAI 官方提供的 Go 语言库，通过 go get 安装，要求 Go 1.26 及以上版本，并为旧版 Go 提供固定的 SDK v3 兼容版本（L34-35）。核心交互接口为 Responses API，支持文本生成、多轮对话、Conversations 会话、流式响应、工具调用与结构化输出；另提供 Responses WebSockets 与 Realtime WebSockets 连接，涉及 lane 复用、恢复策略、接收缓冲上限与服务端限制（最多 16 个活跃响应、32 个命名流、60 分钟连接时长）。js/wasm 环境下 WebSocket 不可用，其余 API 正常。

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

- 提供 Responses API 的文本生成、多轮对话与流式响应
- 支持工具调用与结构化输出（JSON 解码示例）
- 支持 Responses 与 Realtime 两类 WebSocket 连接及 lane 路由/恢复机制
- 为旧版 Go 提供固定版本 SDK 的兼容路径

## 适用场景

- 在 Go 后端服务中调用 OpenAI 模型生成文本
- 构建需要工具调用与结构化输出的多轮对话应用
- 使用 WebSocket 建立低延迟的实时语音/响应会话

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L47: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3547 --> 3577
    line [3549, 3554, 3556, 3557, 3558, 3557, 3558, 3561, 3562, 3563, 3566, 3565, 3569, 3570, 3571, 3569, 3572, 3573, 3574, 3575]
```

2026-11-26 3,549 → 2026-12-25 3,575（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `92cb8b9feefd` · [字段定义](../../DATASET.md)*
