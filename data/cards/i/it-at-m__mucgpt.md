# it-at-m/mucgpt

⭐ 70 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/it-at-m/mucgpt) · [官网](https://ki.muenchen.de/ki-systeme/mucgpt) · 组织维护

**面向公共行政部门的 LLM 网页对话与助手共享平台**

由慕尼黑市政府 it@M 构建的面向公共行政的 LLM 网页界面：用户与一个可调用工具（含 MCP）的智能体系统对话，支持共享画布协作，并可创建和分享可复用的 assistants（含各自系统提示词与启用工具的智能体配置）。采用微服务架构：React 前端以 AG-UI 事件流接收 agent 运行、Java RefArch API 网关、两个 Python FastAPI 服务（核心编排与助手配置）、PostgreSQL、Redis/Valkey 与 Keycloak，通过 OpenID Connect 做角色权限管理。镜像发布至 GitHub Container Registry 并镜像到 openCode 注册表。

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

- 可调用工具（含 MCP）的智能体对话与共享画布
- 创建并分享可复用的 assistants 配置（系统提示词+工具）
- 通过 OpenID Connect 提供方实现角色与权限管理
- 微服务架构：React 前端 + Java 网关 + 两个 Python FastAPI 服务

## 适用场景

- 为政府/公共部门部署内部 LLM 对话平台
- 为不同业务科室创建并共享专属 AI 助手
- 需要 SSO 与角色权限管控的组织内 AI 应用

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L41: MUCGPT is a web interface to large language models (LLMs) for public administration, built by it@M (City of Munich)
> L83: MUCGPT uses a modern microservices architecture: a React frontend that receives agent runs as an AG-UI event stream

## 星数曲线

```mermaid
xychart-beta
    title "it-at-m/mucgpt 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-25", "2026-12-03", "2026-12-07"]
    y-axis "stars" 64 --> 71
    line [65, 68, 69, 70, 70]
```

2026-11-07 65 → 2026-12-07 70（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `266cc248af91` · [字段定义](../../DATASET.md)*
