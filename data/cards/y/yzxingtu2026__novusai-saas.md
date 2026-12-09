# yzxingtu2026/novusai-saas

⭐ 33 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/yzxingtu2026/novusai-saas) · [官网](https://nvuai.cc) · 个人维护 · 中文 README

**给企业开发者提供带 AI Agent/RAG 链路的多租户 SaaS 框架**

面向二次开发的多租户 AI SaaS 开发框架，内置平台管理端、企业端、用户端三类产品面，提供 RBAC 权限体系、插件系统、Socket.IO 实时通知、Celery 异步任务、CRUD 代码生成与 Alembic 数据库迁移。AI 侧采用 Agent → Skill → AIGateway 链路，可扩展模型、技能、知识库与工具调用，配合 pgvector 支持知识库场景。提供源码开发与 Docker Compose 两种运行方式，前后端分离（FastAPI + Vue 3）。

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

- Agent → Skill → AIGateway 的业务 AI 链路，可扩展模型、技能、知识库与工具调用
- 多租户数据隔离与 RBAC、菜单权限、数据权限、操作审计
- 后端/前端插件系统与插件生命周期管理
- CRUD 代码生成并支持生成产物回滚

## 适用场景

- 作为企业级 SaaS 产品的工程底座进行二次开发
- 搭建带知识库问答能力的行业 AI 应用
- 构建平台-企业-用户多端隔离的多租户系统

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L14: NovusAI SaaS 是一个面向二次开发的多租户 AI SaaS 开发框架。它提供平台管理端、企业端、用户端、权限体系、插件系统、AI Agent 运行链路、实时通知、附件存储、代码生成与数据库迁移等基础能力，适合作为企业级 
> L27: |AI 运行时|支持 **Agent → Skill → AIGateway** 的业务 AI 链路，可扩展模型、技能、知识库与工具调用。|
> L56: |部署参考|Docker、Docker Compose|

## 星数曲线

```mermaid
xychart-beta
    title "yzxingtu2026/novusai-saas 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-13", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-09"]
    y-axis "stars" 27 --> 34
    line [28, 29, 30, 31, 32, 33, 33]
```

2026-11-10 28 → 2026-12-09 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `211d3ef4ea77` · [字段定义](../../DATASET.md)*
