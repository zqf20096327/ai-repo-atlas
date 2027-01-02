# IHUI-INF-AI/IHUI-AI

⭐ 35 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/IHUI-INF-AI/IHUI-AI) · [官网](https://aizhs.top) · 个人维护 · 中文 README

**面向自托管需求的全栈 AI 平台：模型网关+Agent 编排+多租户后端+8 端前端**

自托管的全栈 AI 平台，由模型网关、Agent 编排（LangGraph+MCP+A2A）、多租户业务后端与多端前端组成。后端为 Fastify+Drizzle+PostgreSQL（RLS 行级安全），AI 服务为 FastAPI+LangGraph+LiteLLM+MCP，数据层使用 PostgreSQL+pgvector+Redis；前端覆盖 Web/小程序/移动/桌面/扩展/CLI 等 9 个 app 包，共享 16 个 packages。提供 RAG 知识库、Agent 市场、计费、i18n 等业务域，部署走 Docker Compose，并附带部署手册、监控与工程守门脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 服务基于 FastAPI + LangGraph + LiteLLM + MCP，承担模型网关、Agent 引擎、RAG 与工作流
- PostgreSQL 行级安全（RLS）多租户 + pgvector 向量检索
- 9 个 app 包覆盖 Web/API/小程序/移动/桌面/扩展/CLI，共享 16 个 packages
- README 数字由脚本现算生成并有守门校验（gen-doc-numbers / check-doc-numbers）

## 适用场景

- 自托管一套带多租户与计费的 LLM 网关和 Agent 平台
- 搭建带 RAG 知识库与 Agent 市场的 AI 业务系统
- 同时提供 Web、小程序、移动 App、桌面等多端 AI 入口

## 场景标签

`Agent 框架` `模型网关` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L45: |一句话|自托管的全栈 AI 平台:模型网关 + Agent 编排 + 多租户业务后端 + 8 端前端|
> L47: |AI 服务|`apps/ai-service` — FastAPI + LangGraph + LiteLLM + MCP(Python)|
> L137: |AI 服务|`apps/ai-service`|FastAPI + LangGraph + LiteLLM + MCP|模型网关、Agent 引擎、RAG、工作流|

## 星数曲线

```mermaid
xychart-beta
    title "IHUI-INF-AI/IHUI-AI 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-12-03 32 → 2027-01-02 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `523a5b963bab` · [字段定义](../../DATASET.md)*
