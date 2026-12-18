# it-at-m/mucgpt

⭐ 71 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/it-at-m/mucgpt) · [官网](https://ki.muenchen.de/ki-systeme/mucgpt) · 组织维护

**面向公共行政部门的 LLM 网页助手平台，支持创建与分享助手**

慕尼黑市 it@M 开发的面向公共行政的 LLM 网页界面：用户与一个可调用工具（含 MCP）的 agent 系统对话，在共享画布上协作，并创建、分享可复用的 assistants（含自有系统提示词与启用工具的 agent 配置）。架构为微服务：React 前端经 Java RefArch API 网关接 OpenID Connect 单点登录，两个 Python FastAPI 服务（LangGraph 编排的核心服务、助手配置服务），配合 PostgreSQL、Redis/Valkey 与 Keycloak。镜像发布于 GitHub Container Registry 并镜像至 openCode registry。MIT 许可。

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

- agentic 对话系统，支持工具调用与 MCP
- 可创建并分享带系统提示词的 assistants
- 基于 LangGraph 的核心服务与 AG-UI 事件流前端
- 经 OpenID Connect 提供者做角色与权限管理

## 适用场景

- 为政府/公共部门搭建内部 LLM 问答平台
- 为不同业务岗位配置并共享专属助手
- 需要 SSO 与权限管理的组织内 LLM 部署

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L42: MUCGPT is a web interface to large language models (LLMs) for public administration, built by it@M (City of Munich)
> L84: MUCGPT uses a modern microservices architecture: a React frontend that receives agent runs as an AG-UI event stream

## 星数曲线

```mermaid
xychart-beta
    title "it-at-m/mucgpt 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-03", "2026-12-10", "2026-12-18"]
    y-axis "stars" 67 --> 72
    line [68, 69, 70, 71, 71]
```

2026-11-19 68 → 2026-12-18 71（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7c5155b24370` · [字段定义](../../DATASET.md)*
