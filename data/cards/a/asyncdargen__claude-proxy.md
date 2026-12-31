# asyncdargen/claude-proxy

⭐ 15 · Kotlin · MIT · 推送 2026-12-28 · [GitHub](https://github.com/asyncdargen/claude-proxy) · 个人维护

**自托管多账号轮换代理：为 Claude Code 和 Anthropic API 池化账号额度**

自托管的账号池代理基础设施：存储多个 Anthropic 账号（OAuth 订阅和/或 API key），按优先级将请求路由到限流窗口仍有余量的账号，超阈值后切换；支持跨账号透明重试、流中故障转移、每用户每日美元限额与 AES-256-GCM 密钥加密。除 Claude Code 数据通路外，还暴露 OpenAI Chat Completions 与 Anthropic Messages 两个兼容网关，供 SDK、agent 框架等任意客户端接入。提供 React 管理界面展示费用、利用率与统计，以 Docker 镜像分发，组件含 Kotlin 服务、Go 数据面与 nginx web 容器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于优先级的账号轮换与 opt-in fallback、跨账号透明重试与流中 failover
- 从 anthropic-ratelimit-unified 响应头实时追踪 5h/7d 限流窗口
- OpenAI/Anthropic 兼容双路由网关，支持每用户/每 token 限额与统计
- React 管理 UI：费用、时间序列、MCP 工具调用计数、用户角色权限

## 适用场景

- 团队池化多个 Claude 订阅账号供 Claude Code 使用
- 把任意 OpenAI 兼容客户端接到自有账号池并设置个人限额
- 跟踪账号限流窗口消耗与每用户花费

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A self-hosted, multi-account rotating proxy for **Claude Code** and the Anthropic API.
> L12: Beyond the Claude Code datapath, the same account pool is exposed through two **API routing
> L17: > **Scope & responsibility.** This is infrastructure for routing *your own* accounts. Sharing

## 星数曲线

```mermaid
xychart-beta
    title "asyncdargen/claude-proxy 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-15", "2026-12-27", "2026-12-31"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-01 13 → 2026-12-31 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c113a56f6d87` · [字段定义](../../DATASET.md)*
