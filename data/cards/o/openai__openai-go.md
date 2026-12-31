# openai/openai-go

⭐ 3,582 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**Go 语言官方 SDK：在 Go 应用中访问 OpenAI REST API**

OpenAI 官方维护的 Go 语言库，封装 REST API 的访问。安装方式为 go get 导入 GitHub 模块（当前主版本 v4，要求 Go 1.26 及以上，HTTP/2 安全修复需特定补丁版本）。README 展示 Responses API 的文本生成、多轮对话、Conversations、流式输出、工具调用、结构化输出（JSON 解码）、Responses WebSocket 连接（lane 分流、恢复、compaction）以及 Realtime WebSocket 会话等用法。完整 API 列表见 api.md。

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

- 官方 Go 库，提供 OpenAI REST API 的类型化访问
- 支持 Responses API：流式输出、工具调用、结构化输出
- 支持 Responses 与 Realtime 的 WebSocket 连接（lane/恢复/compaction 机制）
- 旧 Go 版本提供 SDK v3 钉版方案

## 适用场景

- 在 Go 服务端调用 OpenAI 模型生成文本
- 构建多轮对话与工具调用应用
- 实现流式响应的实时 UI
- 使用 Realtime WebSocket 建立实时会话

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L45: The full API of this library can be found in api.md.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9730fbfafc15` · [字段定义](../../DATASET.md)*
