# openai/openai-go

⭐ 3,563 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**Go 开发者接入 OpenAI REST API 的官方 SDK**

OpenAI 官方维护的 Go 语言库，从 Go 应用中访问 OpenAI REST API。以 go get 安装，要求 Go 1.26 及以上版本，并给出旧 Go 版本对应的 SDK 版本锁定指引。提供 Responses API（文本生成、多轮对话、流式输出、工具调用、结构化输出）、Responses 与 Realtime 两类 WebSocket 连接，文档覆盖 lane/turn/恢复机制、服务端压缩与服务端限制（连接时长、并发响应数、stream 上限）。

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
- Responses WebSockets 与 Realtime WebSockets 连接支持
- lane/turn 分路与断线恢复机制（Reconnect/Recover）
- 版本要求 Go 1.26+，并给出旧版 Go 的 SDK 版本锁定方案

## 适用场景

- 在 Go 后端服务中调用 OpenAI 模型生成文本
- 构建需要流式输出与多轮对话的应用
- 实现工具调用与结构化 JSON 输出

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L47: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3532 --> 3565
    line [3535, 3534, 3535, 3539, 3541, 3542, 3544, 3545, 3547, 3549, 3554, 3556, 3557, 3558, 3557, 3558, 3561, 3562, 3563, 3563]
```

2026-11-12 3,535 → 2026-12-11 3,563（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `95f20733e39c` · [字段定义](../../DATASET.md)*
