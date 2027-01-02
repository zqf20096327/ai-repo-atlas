# Complete-tokenistt/tokenistt

⭐ 15 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Complete-tokenistt/tokenistt) · [官网](tokenistt.com) · 组织维护

**给团队提供的 AI 支出可见性与治理自托管网关**

自托管的 OpenAI 兼容 API 网关，位于所用 AI 提供方之前，提供支出追踪、预算、策略、审批、成本感知路由与审计日志。以 Docker Compose 一键启动（含 Postgres、Redis、网关、仪表盘），附 Python/TypeScript SDK、VS Code 扩展、CLI 和 MCP 服务器，可对接 Continue、Cline、Cursor 等工具。附带 runaway agent breaker，检测并按模式停止异常 agent 运行；默认 alert_only，内部错误时放行请求。项目自称处于早期阶段，无客户或基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容网关：支出追踪、预算（alert_only/auto_throttle/hard_cap）、策略与审批、成本感知路由
- Runaway agent breaker：无模型参与的循环检测，enforce 模式仅停止异常的那次 agent 运行
- 支出归因到团队/项目/仓库/工单/客户，连接 GitHub、Jira、Slack、Linear 等数据源
- 默认离线 mock: 提供方，无需任何 provider key 即可运行全部流程

## 适用场景

- 追踪团队在各 AI 提供方上的请求成本与用量
- 给 agent 运行设置预算并在失控时自动停止
- 按团队/仓库/工单归因 AI 花费并审计管理操作

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: One OpenAI-compatible gateway in front of every AI provider you use — spend tracking, budgets, policies,
> L178: **Providers:** OpenAI · Anthropic · Azure OpenAI · AWS Bedrock · Groq · Together AI · Google Gemini · Ollama · and
> L171: |🔀 **Routing**|Opt-in rules choose `cheapest`, `fastest`, `policy` or `fallback` targets, with a dry-run simulator

## 星数曲线

```mermaid
xychart-beta
    title "Complete-tokenistt/tokenistt 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [16, 15, 15]
```

2026-12-04 16 → 2027-01-02 15（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `45f2173ca284` · [字段定义](../../DATASET.md)*
