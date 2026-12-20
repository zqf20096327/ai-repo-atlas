# qelos-io/qelos

⭐ 53 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/qelos-io/qelos) · [官网](https://qelos.io) · 组织维护

**给开发者提供带 AI agent 管理的后端应用层网关**

Qelos 是一个应用层网关平台，为应用提供托管后端：通过 blueprints 定义数据模型自动生成 CRUD RESTful API，内置认证授权、多租户工作区、权限管理、事件/审计日志，并支持创建与管理 AI agent（配置工具/函数，通过 SDK 或 widget 嵌入聊天机器人）。提供 JS/TS 与 Python SDK、各框架中间件（Express/Next.js/Nuxt/Fastify/NestJS/FastAPI）及 CLI。要求 Node.js v20+、pnpm 与 Docker 本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API 网关基于 blueprints 自动生成数据模型 CRUD
- AI agent 创建管理，支持配置工具/函数并嵌入 SDK 或 widget
- 提供 JavaScript/TypeScript 与 Python 双 SDK 及 6 种框架中间件
- 多租户工作区、权限角色与事件审计日志内置

## 适用场景

- 为新应用快速搭建带认证与权限的后端 API
- 在应用中嵌入由平台管理的 AI 聊天代理
- 搭建多租户 SaaS 的工作区与权限体系
- 通过 CLI 生成项目脚手架与 IDE 规则

## 场景标签

 · 领域:后端开发平台/AI 应用基础设施

## 证据(README 行号)

> L12: Qelos is an **AI-first application layer gateway**. It gives your application a
> L20: |**API gateway**|RESTful endpoints backed by MongoDB; define your data model with blueprints, get CRUD + AI + auth 
> L58: - **AI Agents** — create and manage chatbots, configure tools/functions, embed via SDK or widget

## 星数曲线

```mermaid
xychart-beta
    title "qelos-io/qelos 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-13", "2026-12-20"]
    y-axis "stars" 52 --> 55
    line [54, 53, 53]
```

2026-11-21 54 → 2026-12-20 53（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `516e5397849b` · [字段定义](../../DATASET.md)*
