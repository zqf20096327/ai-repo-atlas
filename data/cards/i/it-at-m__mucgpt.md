# it-at-m/mucgpt

⭐ 72 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/it-at-m/mucgpt) · [官网](https://ki.muenchen.de/ki-systeme/mucgpt) · 组织维护

**面向公共行政的 LLM 网页助手平台，可创建共享助手**

由慕尼黑市政府 it@M 团队构建的面向公共行政的 LLM Web 界面。用户与具备工具调用（含 MCP）、共享画布的 agentic 系统对话，并可创建和分享带独立系统提示与启用工具的可复用助手配置。架构为微服务：React 前端（AG-UI 事件流）、Java RefArch API 网关（OIDC 单点登录）、两个 Python FastAPI 服务（LangGraph 编排核心与助手服务）、PostgreSQL、Redis/Valkey 与 Keycloak。容器镜像发布于 GitHub Container Registry 并镜像至 openCode registry；详细配置与运行说明在独立文档站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向公共行政的 LLM Web 界面，含角色与权限管理（经 OpenID Connect）
- Agentic 系统：工具调用（含 MCP）、共享画布协作
- 可创建并分享可复用的助手配置（系统提示+启用工具）
- 微服务架构：React + FastAPI(LangGraph) + Java 网关 + PostgreSQL/Redis/Keycloak

## 适用场景

- 为政府部门部署受控的 LLM 对话与助手平台
- 按业务场景创建并共享定制助手
- 通过 OIDC/Keycloak 集成组织内部的登录与权限管理

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L42: MUCGPT is a web interface to large language models (LLMs) for public administration, built by it@M (City of Munich)
> L84: MUCGPT uses a modern microservices architecture: a React frontend that receives agent runs as an AG-UI event stream

## 星数曲线

```mermaid
xychart-beta
    title "it-at-m/mucgpt 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-10", "2026-12-23", "2026-12-25"]
    y-axis "stars" 68 --> 73
    line [69, 70, 71, 72, 72]
```

2026-11-26 69 → 2026-12-25 72（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bec29ead72a3` · [字段定义](../../DATASET.md)*
