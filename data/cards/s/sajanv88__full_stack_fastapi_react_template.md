# sajanv88/full_stack_fastapi_react_template

⭐ 51 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/sajanv88/full_stack_fastapi_react_template) · 个人维护

**多租户全栈 Web 模板：FastAPI+React 起步套件**

以 FastAPI 后端（Clean Architecture 分层）与 React 18/TypeScript 前端组成的多租户应用模板，内置 JWT 认证、Passkey/Magic Link 登录、租户与子域名隔离、RBAC、Azure Blob/S3 存储抽象、Stripe 订阅计费、按租户的功能开关，以及带流式输出的本地模型聊天界面。技术栈含 MongoDB（Beanie ODM）、Redis、Celery、LangChain；通过 Docker Compose 启动本地开发环境，提供 Helm Chart 用于 Kubernetes 部署，另有已部署演示与登录凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户隔离：子域名/自定义域名路由与租户级配置
- JWT 认证加 Passkey、Magic Link 与可配置 SSO
- Stripe 支付集成：产品、计费计划、订阅与发票管理
- 本地 AI 模型聊天界面，支持流式输出、历史记录与模型切换

## 适用场景

- 为 SaaS 产品搭建多租户后端与前端起点
- 需要租户级订阅计费与功能开关的业务系统
- 在自有应用中接入本地 AI 模型聊天功能

## 场景标签

 · 领域:Web 开发/应用模板

## 证据(README 行号)

> L3: A modern full-stack Multi-tenant application template featuring a FastAPI backend with Clean Architecture, React fro
> L38: ### 🤖 AI Chat Interface
> L43: - **Responsive Design**: Mobile-optimized chat interface

## 星数曲线

```mermaid
xychart-beta
    title "sajanv88/full_stack_fastapi_react_template 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-12-05"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-11-02 50 → 2026-12-05 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3a8ebe6fd776` · [字段定义](../../DATASET.md)*
