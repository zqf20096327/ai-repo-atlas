# openai/openai-go

⭐ 3,569 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**面向 Go 开发者的 OpenAI API 官方 SDK**

OpenAI 官方提供的 Go 语言库，为 Go 应用提供对 OpenAI REST API 的访问。文档覆盖 Responses API 文本生成、多轮对话、Conversations、流式输出、工具调用与结构化输出，并提供 Responses WebSockets 与 Realtime WebSockets 连接能力，含 lane 路由、增量快照累积、恢复/重连与上下文压缩等协议细节。要求 Go 1.26 及以上，旧 Go 版本需固定旧版 SDK，且旧版不再保证安全修复。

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

- 通过 go get 安装的官方 Go SDK，要求 Go 1.26+
- 支持 Responses API：文本生成、多轮对话、流式输出、工具调用、结构化输出
- 提供 Responses 与 Realtime 的 WebSocket 连接、lane 复用与错误恢复机制
- 提供 v3→v4 迁移指引与旧 Go 版本的版本固定方案

## 适用场景

- 在 Go 服务端接入 OpenAI API 生成文本
- 构建带工具调用与结构化输出的多轮对话应用
- 使用 WebSocket 建立长连接的流式/实时交互

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: # OpenAI Go API Library
> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L47: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 20 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 3532 --> 3572
    line [3535, 3539, 3541, 3542, 3544, 3545, 3547, 3549, 3554, 3556, 3557, 3558, 3557, 3558, 3561, 3562, 3563, 3566, 3565, 3569]
```

2026-11-15 3,535 → 2026-12-14 3,569（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `79c5bc985c4e` · [字段定义](../../DATASET.md)*
