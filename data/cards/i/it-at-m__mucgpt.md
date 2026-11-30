# it-at-m/mucgpt

⭐ 69 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/it-at-m/mucgpt) · [官网](https://ki.muenchen.de/ki-systeme/mucgpt) · 组织维护

**面向公共行政的 LLM 助手 Web 平台**

由慕尼黑市政府 IT 部门 it@M 开发的 LLM 交互系统：用户通过 Web 界面与 LLM 对话，核心服务基于 LangGraph 构建 agent 架构，可调用工具并生成回复。用户可创建个性化助手（工具与系统提示词的配置）并在组织内分享。架构为微服务：React 前端经 AG-UI 协议接收事件流，FastAPI 后端、Spring Cloud Gateway 网关、PostgreSQL 数据库、Keycloak 认证（OpenID Connect SSO）。文档解析当前仅支持 Xberg 后端；Langfuse 观测为可选组件。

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

- 用户可创建并分享个人助手（工具集+系统提示词配置）
- LangGraph agent 架构，通过 AG-UI 协议向前端流式传输工具调用与状态事件
- 集成 Keycloak 实现 OpenID Connect 单点登录与角色权限管理
- 镜像发布至 GitHub Container Registry 与 openCode registry

## 适用场景

- 为公共机构部署组织内部的 LLM 助手平台
- 为不同业务场景创建并分享配置化的专属助手
- 需要 SSO 认证与权限管控的 LLM 接入场景

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L42: MUCGPT is a system that enables users to interact with a large language model (LLM) through a web interface. This i
> L95: - **Core Service**: LLM agent orchestration and tool integration
> L46: Users can create their own assistants and share them within the organization. A personal assistant is a configurati

## 星数曲线

```mermaid
xychart-beta
    title "it-at-m/mucgpt 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-30"]
    y-axis "stars" 64 --> 70
    line [66, 67, 65, 68, 69, 69]
```

2026-10-28 66 → 2026-11-30 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `02846bec073b` · [字段定义](../../DATASET.md)*
