# tenson-dev/tenson

⭐ 3 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tenson-dev/tenson) · [官网](https://tenson.dev) · 组织维护 · 中文 README

**企业级 RBAC 后台与 AI Agent 共享权限的通用开发底座**

以 pnpm monorepo 组织的全栈 TypeScript 底座，包含 TanStack Start 后台、Hono OpenAPI 服务、Drizzle ORM 数据层。RBAC 部分提供部门树、权限目录、行级数据范围、多因素认证、OIDC 单点登录、审计日志。AI Agent 平台部分提供智能体定义、对话工作台、知识库（pgvector）、MCP 工具源、AI 计量与配额；智能体调用工具时受发起人权限约束。支持 Node.js 24 + Docker Compose 本地启动，GHCR 提供双架构生产镜像与 Helm Chart。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 智能体工具调用受发起人权限与数据范围约束，含人工审批（HITL）
- 知识库结合 PostgreSQL 全文检索与 pgvector 向量检索，检索结果受数据范围限制
- AI 计量模块按全局/部门/用户/智能体四类范围设置配额
- 通过模型连接管理 llm/embedding/rerank/asr，可发现并拉取本地 Ollama 模型

## 适用场景

- 搭建需要行级数据权限的企业后台管理系统
- 为内部智能体开放受权限约束的业务工具能力
- 统一管理组织内 LLM 用量与部门配额

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L2:  业务无关的通用开发底座，集成企业级 RBAC 后台与 AI Agent 平台
> L18: Tenson 让后台操作和 AI 智能体共用一套权限规则。智能体调用工具时，仍受发起人的权限和数据范围约束。团队可以独立开发业务模块，再把其中的能力开放给智能体。
> L49: - **智能体定义** — 在 `/agent/definitions` 为多个智能体分别设置指令、工具和可见角色。子智能体只能在发起人的权限内执行只读任务，委派深度和次数均受限。

## 星数曲线

```mermaid
xychart-beta
    title "tenson-dev/tenson 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d47f00bc3b2e` · [字段定义](../../DATASET.md)*
