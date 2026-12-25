# yusufaksn/grafana-ai-ops

⭐ 3 · Kotlin · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/yusufaksn/grafana-ai-ops) · 个人维护

**面向运维/开发者的 Grafana 可观测性 AI 问答助手**

基于 Grafana MCP 的可观测性助手：通过只读 MCP 工具读取 Prometheus 指标与 Loki 日志，以自然语言回答应用性能、服务健康与数据库问题。技术栈为 Kotlin/Spring AI 后端加 Angular 前端，支持多提供商多模型动态选择、管理员管理系统提示词与 MCP 工具、按用户和模型的每日/每月 token 配额、JWT 认证与角色控制、会话持久化于 PostgreSQL。README 明确声明仅面向开发与实验用途，未经生产审计，配额为软限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过只读 Grafana MCP 工具查询 Prometheus 指标与 Loki 日志
- 多提供商支持：Ollama、OpenAI、Anthropic、Google Gemini，按请求动态选模型
- 按用户与模型的每日/每月 token 配额及用量报告
- 管理员可管理系统提示词与 MCP 工具启用状态，无需重启

## 适用场景

- 用自然语言排查服务性能与健康问题
- 调查慢 SQL 并从 Loki 日志取证分析
- 团队内按用户配额管理 LLM 用量

## 场景标签

 · 领域:运维/可观测性

## 证据(README 行号)

> L3: AI-powered observability assistant for investigating application performance, service health, and database issues th
> L9: Grafana AI Ops combines Prometheus metrics and Loki logs through Grafana MCP with a Kotlin/Spring AI backend and an 
> L31: The AI Ops service checks the authenticated user's quota, resolves the selected provider and model, loads the defau

## 星数曲线

```mermaid
xychart-beta
    title "yusufaksn/grafana-ai-ops 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ea6e2e0e4468` · [字段定义](../../DATASET.md)*
