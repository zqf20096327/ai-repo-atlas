# openai/openai-go

⭐ 3,572 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/openai/openai-go) · 组织维护

**OpenAI 官方 Go SDK：在 Go 应用中访问 OpenAI API**

OpenAI 官方维护的 Go 语言库，为 Go 应用提供对 OpenAI REST API 的访问。通过 go get 安装，要求 Go 1.26 及以上（旧版本 Go 需固定使用 v3 旧版 SDK）。README 展示 Responses API 文本生成、多轮对话、流式响应、工具调用、结构化输出，以及 Responses WebSockets（lanes/fork/恢复机制、服务端 compaction）和 Realtime WebSockets 会话连接。API 完整清单见 api.md。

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

- 提供 Responses API 的文本生成、多轮对话与流式响应访问
- 支持工具调用与结构化输出（JSON 解码示例）
- 支持 Responses WebSockets 连接，含 lanes、fork、错误恢复与缓冲配置
- 提供 Realtime WebSockets 会话连接

## 适用场景

- 在 Go 后端服务中调用 OpenAI 模型生成文本
- 构建需要流式输出与工具调用的对话应用
- 通过 WebSockets 建立长连接的多轮/实时会话

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The OpenAI Go library provides convenient access to the OpenAI REST API
> L6: from applications written in Go.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-go 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3543 --> 3574
    line [3545, 3547, 3549, 3554, 3556, 3557, 3558, 3557, 3558, 3561, 3562, 3563, 3566, 3565, 3569, 3570, 3571, 3569, 3572]
```

2026-11-23 3,545 → 2026-12-22 3,572（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8181ca4fa590` · [字段定义](../../DATASET.md)*
