# openai/openai-go

⭐ 3,558 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**Go 应用接入 OpenAI REST API 的官方 SDK**

OpenAI 官方提供的 Go 语言库，封装 REST API 的访问：支持 Responses API 的文本生成、多轮对话、流式输出、工具调用、结构化输出，以及 Responses WebSockets 长连接（含 lane 路由、错误恢复、增量快照与上下文压缩）和 Realtime WebSocket 会话。通过 go get 安装，要求 Go 1.26 及以上，旧版本 Go 需固定旧版 SDK。面向使用 Go 开发、需调用 OpenAI 模型的开发者。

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

- 官方 Go SDK，封装 OpenAI REST API
- 支持 Responses API：生成、多轮、流式、工具调用、结构化输出
- Responses WebSockets：lane 路由、恢复、响应累积器
- Realtime WebSocket 会话接入

## 适用场景

- 在 Go 服务端调用 OpenAI 模型生成文本
- 构建需要流式输出与工具调用的应用
- 通过 WebSocket 维护长连接的实时对话/语音场景

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L16: 	"github.com/openai/openai-go/v3" // imported as openai

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3500 --> 3563
    line [3517, 3519, 3505, 3531, 3534, 3535, 3534, 3535, 3539, 3541, 3542, 3544, 3545, 3547, 3549, 3554, 3556, 3557, 3558, 3557, 3558]
```

2026-11-01 3,517 → 2026-12-04 3,558（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `69714c8817f5` · [字段定义](../../DATASET.md)*
