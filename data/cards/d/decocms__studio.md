# decocms/studio

⭐ 423 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/decocms/studio) · [官网](https://decocms.com/studio) · 组织维护

**给 AI agent 与组织提供统一 MCP 接入层的开源平台**

deco Studio 是面向 AI agent 的开源 context layer：通过 MCP 连接 GitHub、Slack、Postgres、Sentry 等系统，集中管理认证、令牌保管与工具级授权；提供模型路由（OpenRouter 或直连各家 provider）、SSO/RBAC、审计日志、用量与成本核算、Virtual MCP 与多租户隔离。本身不创建 agent、不含对话界面，deco Chat 是独立产品。支持 Docker Compose 本地自托管及 Helm/Kubernetes 部署，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 组织级 MCP 注册与一键 OAuth，令牌存于加密 vault，共享能力而非凭据
- Virtual MCP 单端点暴露工具集，支持全量/智能选择/沙箱代码执行三种策略
- OpenRouter 或直连 Anthropic/OpenAI/Google 的可替换模型路由
- 按用户、模型、工具追踪延迟、错误、令牌与成本的观测面板

## 适用场景

- 团队统一管理 agent 可用的 MCP 工具接入而不下发凭据
- 企业以 SSO/RBAC 和审计日志治理 agent 对内部系统的访问
- 自托管平台集中核算各团队/连接的模型与工具调用成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L24: > TL;DR: Studio is the open-source context layer for AI agents. Create connections and MCPs once, then give your ag
> L28: Studio is the open-source context layer for AI agents. It provides model routing, MCP authentication, SSO, RBAC, au
> L30: Studio connects tools and data through MCPs, giving agents governed access to systems such as GitHub, Slack, Postgr

## 星数曲线

```mermaid
xychart-beta
    title "decocms/studio 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-22", "2026-12-25"]
    y-axis "stars" 417 --> 424
    line [418, 419, 420, 421, 422, 423, 423]
```

2026-11-26 418 → 2026-12-25 423（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `041ba98ecfc0` · [字段定义](../../DATASET.md)*
