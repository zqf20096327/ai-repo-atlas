# decocms/studio

⭐ 423 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/decocms/studio) · [官网](https://decocms.com/studio) · 组织维护

**面向 AI agent 的开源上下文层：统一管理 MCP 连接与模型接入**

为 AI agent 提供受管访问的上下文层：通过 MCP 连接 GitHub、Slack、Postgres 等系统，token 存于加密保险库并按组织/角色授予工具级权限。提供模型路由（OpenRouter 或直连多家 provider）、Virtual MCPs 工具集组合、SSO/RBAC、审计日志与用量成本核算。以 Bun/TypeScript 编写，含 Web 管理界面与 Hono API，支持本地自托管、Docker Compose 与 Kubernetes 部署；本身不创建 agent、不提供对话界面。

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

- 组织级注册 MCP 服务器，一键 OAuth，token 存于加密保险库
- Virtual MCPs：一个端点按策略暴露工具集（全量/智能筛选/沙箱按需加载）
- 模型路由可互换：OpenRouter 或直连 Anthropic/OpenAI/Google
- 按用户、模型、工具追踪延迟、错误、token 与成本的观测面板

## 适用场景

- 为组织内的 agent 统一管理工具与数据连接而不共享凭据
- 自托管网关集中记录与核算模型和工具调用的成本
- 以 SSO 与 RBAC 控制团队成员对工具的访问范围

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
    x-axis ["2026-11-24", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-22", "2026-12-23"]
    y-axis "stars" 417 --> 424
    line [418, 419, 420, 421, 422, 423, 423]
```

2026-11-24 418 → 2026-12-23 423（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1488d17b3cc4` · [字段定义](../../DATASET.md)*
