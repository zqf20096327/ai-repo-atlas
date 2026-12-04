# openai/openai-go

⭐ 3,558 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**OpenAI API 的官方 Go SDK：在 Go 应用中接入 OpenAI**

OpenAI 官方维护的 Go 语言库，为 Go 应用提供对 OpenAI REST API 的访问。通过 go get 引入，要求 Go 1.26 及以上版本（旧 Go 版本需固定使用旧版 SDK）。README 展示了 Responses API 的文本生成、多轮对话、流式响应、工具调用、结构化输出等用法，并覆盖 Responses WebSockets（lane/turn 机制、缓冲限制、恢复与压缩）与 Realtime WebSockets 会话。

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

- 支持 Responses API：文本生成、多轮对话、流式响应、工具调用
- 支持结构化输出与 Responses WebSockets 连接（lane 路由、增量快照、恢复）
- 支持 Realtime WebSockets 会话
- 提供完整 API 参考文档与可运行示例

## 适用场景

- 在 Go 后端服务中调用 OpenAI 模型生成文本
- 构建带流式输出的对话应用
- 通过工具调用与结构化输出集成模型到业务流程
- 使用 Realtime WebSockets 建立实时会话

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: # OpenAI Go API Library
> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L43: ## Usage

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `206d30517465` · [字段定义](../../DATASET.md)*
