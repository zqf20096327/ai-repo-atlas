# openai/openai-go

⭐ 3,561 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**OpenAI 官方 Go SDK：在 Go 应用中调用 OpenAI API**

OpenAI 官方维护的 Go 语言库，提供对 OpenAI REST API 的访问。覆盖 Responses API（文本生成、多轮对话、流式输出、工具调用、结构化输出）、Responses WebSockets（lane 路由、断线恢复、事件累积器）、Realtime WebSockets 会话等。通过 go get 安装，要求 Go 1.26 及以上（含 HTTP/2 安全补丁版本），旧版 Go 需固定对应 SDK v3 版本；js/wasm 环境不支持 WebSocket 连接，其余 API 可用。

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
- Responses WebSockets：lane 路由、增量快照累积器、显式恢复（Reconnect/Recover）
- Realtime WebSockets 会话接入
- 版本支持策略：旧版 Go 对应固定 v3.x SDK 版本

## 适用场景

- 在 Go 后端服务中调用 OpenAI 模型生成文本
- 构建需要流式输出与工具调用的应用
- 建立长连接的实时（Realtime）交互应用

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L47: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 
> L281: Use `client.Realtime.Connect` to open a Realtime session. The `realtime` package

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 21 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 3500 --> 3566
    line [3505, 3531, 3534, 3535, 3534, 3535, 3539, 3541, 3542, 3544, 3545, 3547, 3549, 3554, 3556, 3557, 3558, 3557, 3558, 3561, 3561]
```

2026-11-06 3,505 → 2026-12-06 3,561（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `79ce99bcc27e` · [字段定义](../../DATASET.md)*
