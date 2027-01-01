# tonghaoch/copilot-proxy-go

⭐ 23 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/tonghaoch/copilot-proxy-go) · 个人维护

**把 GitHub Copilot 订阅转成本地 OpenAI/Anthropic 兼容 API 的代理**

Go 编写的本地代理服务，将 GitHub Copilot 订阅转换为 OpenAI 与 Anthropic 兼容的 API 端点，支持 Chat Completions、Responses、Messages 与 Embeddings 四种接口，并提供 Anthropic 请求到不同后端的自动翻译、SSE 流式事件转换与思考块翻译。带 GitHub OAuth 设备码授权与 token 自动刷新；内置本地 dashboard 展示用量、请求指标与配额，支持 API key 认证、代理环境变量路由与 token 花费预算。默认绑定 127.0.0.1:4141，面向使用 Claude Code、Codex CLI 等兼容客户端的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 与 Anthropic 兼容端点（Chat Completions/Responses/Messages/Embeddings）
- 为 Claude Code 与 Codex CLI 提供一键启动与环境生成
- GitHub OAuth 设备码授权与 Copilot token 自动刷新
- 本地 dashboard 展示用量、指标与配额，支持 token 花费预算

## 适用场景

- 让 Claude Code 使用 GitHub Copilot 订阅中的模型
- 将 OpenAI/Anthropic 兼容客户端指向本地代理端点
- 在受限网络下通过代理环境变量访问 Copilot 服务
- 本地查看请求用量与配额并设置花费预算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: copilot-proxy-go is a local Go proxy that turns your GitHub Copilot subscription into OpenAI-compatible and Anthrop
> L25: - **OpenAI + Anthropic compatible** — supports Chat Completions, Responses, Messages, and Embeddings

## 星数曲线

```mermaid
xychart-beta
    title "tonghaoch/copilot-proxy-go 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-01"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-26 22 → 2027-01-01 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7ea1920a7de6` · [字段定义](../../DATASET.md)*
