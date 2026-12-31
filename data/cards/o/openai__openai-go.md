# openai/openai-go

⭐ 3,582 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**Go 应用的 OpenAI API 官方 SDK：接入 Responses/Realtime 等接口**

OpenAI 官方 Go 语言库，供 Go 应用调用 OpenAI REST API。覆盖 Responses API 文本生成、多轮对话、流式输出、工具调用与结构化输出，支持 Responses WebSocket 连接（lane 分流、增量累积快照、恢复机制、compaction）及 Realtime WebSocket 会话。要求 Go 1.26 及以上，通过 go get 安装，v4 含少量破坏性变更并附迁移指南。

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

- 官方 Go SDK，支持 Responses API 文本生成与多轮对话
- 流式输出、工具调用与结构化输出示例
- Responses WebSocket：lane 并发、增量快照与恢复机制
- Realtime WebSocket 会话接入

## 适用场景

- 在 Go 服务端接入 OpenAI 生成文本或结构化数据
- 构建基于工具调用的 agent 应用
- 用 WebSocket 建立长连接的多轮流式对话

## 场景标签

 · 领域:LLM 基础设施/API 接入

## 证据(README 行号)

> L1: # OpenAI Go API Library
> L5: The OpenAI Go library provides convenient access to the OpenAI REST API

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 3555 --> 3584
    line [3557, 3558, 3557, 3558, 3561, 3562, 3563, 3566, 3565, 3569, 3570, 3571, 3569, 3572, 3573, 3574, 3575, 3576, 3582]
```

2026-12-01 3,557 → 2026-12-31 3,582（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `49b541822669` · [字段定义](../../DATASET.md)*
