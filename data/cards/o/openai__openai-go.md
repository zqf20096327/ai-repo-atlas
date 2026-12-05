# openai/openai-go

⭐ 3,561 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**OpenAI API 的官方 Go 语言 SDK，供 Go 应用接入**

该仓库是 OpenAI 官方维护的 Go 客户端库，为 Go 应用提供对 OpenAI REST API 的访问。通过 go get 安装，要求 Go 1.26 及以上。README 展示的主要用法围绕 Responses API：文本生成、多轮对话、Conversations、流式响应、工具调用与结构化输出，并提供 Responses WebSockets 与 Realtime WebSockets 连接能力，包括 lane 路由、增量快照累积、断线恢复与服务端压缩（compaction）等协议细节。库本身不包含模型，只负责请求构造与响应解析。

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

- 官方 Go SDK，通过 go get 安装，提供对 OpenAI REST API 的类型化访问
- 支持 Responses API 的流式输出、工具调用与结构化输出
- 提供 Responses 与 Realtime 两种 WebSocket 连接模式，含 lane 路由与断线恢复机制
- 支持服务端 compaction 与 Responses 累积器（ResponseAccumulator）

## 适用场景

- 在 Go 后端服务中调用 OpenAI 模型生成文本
- 构建需要流式响应与工具调用的 Go 应用
- 建立实时语音/实时会话的 WebSocket 连接
- 需要结构化 JSON 输出的推理流程集成

## 场景标签

 · 领域:AI 生态/SDK 与 API 客户端

## 证据(README 行号)

> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L47: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 3500 --> 3566
    line [3519, 3505, 3531, 3534, 3535, 3534, 3535, 3539, 3541, 3542, 3544, 3545, 3547, 3549, 3554, 3556, 3557, 3558, 3557, 3558, 3561]
```

2026-11-02 3,519 → 2026-12-05 3,561（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `06f7087f3ea6` · [字段定义](../../DATASET.md)*
