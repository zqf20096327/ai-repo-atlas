# openai/openai-go

⭐ 3,571 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**OpenAI API 官方 Go SDK：在 Go 应用中接入 OpenAI 模型**

OpenAI 官方维护的 Go 语言库，为 Go 应用提供对 OpenAI REST API 的访问。覆盖 Responses API（文本生成、多轮对话、流式输出）、工具调用、结构化输出，以及 Responses 与 Realtime 两类 WebSocket 连接（含 lane 路由、增量快照、错误恢复与服务端限流说明）。通过 go get 安装，要求 Go 1.26 及以上（旧 Go 版本对应固定 SDK 版本）。面向使用 Go 语言接入 OpenAI API 的开发者。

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

- 官方 Go 库，支持 Responses API 文本生成、多轮对话与流式输出
- 支持工具调用与结构化输出（JSON 解码示例）
- Responses WebSocket 连接：多 lane 路由、ResponseAccumulator 增量快照与显式恢复机制
- Realtime WebSocket 会话接入

## 适用场景

- 在 Go 服务端调用 OpenAI 模型生成文本
- 构建带工具调用与结构化输出的应用
- 通过 WebSocket 维持长连接的流式/实时响应场景

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L47: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 3536 --> 3574
    line [3539, 3541, 3542, 3544, 3545, 3547, 3549, 3554, 3556, 3557, 3558, 3557, 3558, 3561, 3562, 3563, 3566, 3565, 3569, 3570, 3571]
```

2026-11-18 3,539 → 2026-12-17 3,571（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5ba7f2148544` · [字段定义](../../DATASET.md)*
