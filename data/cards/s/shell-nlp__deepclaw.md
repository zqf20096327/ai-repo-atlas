# shell-nlp/deepclaw

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/shell-nlp/deepclaw) · 组织维护 · 中文 README

**企业级智能体工作台：单进程承载 Agent 运行时、RAG 与渠道接入**

以 FastAPI 单进程提供 AG-UI 运行时、知识库、技能管理、IM 渠道接入与前端界面的智能体工作台。通用与 RAG 智能体通过同一 agentId 切换，会话状态由 LangGraph checkpoint 持久化到 PostgreSQL；内置飞书/钉钉/微信渠道绑定、工具调用前人工审批（HITL）、OIDC 单点登录、RBAC 角色权限、多用户沙箱隔离与日志管理。需 Python ≥3.12 与 OpenAI 兼容模型网关，前端需另行用 pnpm 启动，公开注册默认关闭、账号由管理员创建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 AG-UI 运行时：浏览器与 IM 渠道走同一 `/api/agui/runs`，SSE 流式返回与断线重放
- 多智能体自动发现：新增 Agent 子类即被注册表加载，无需改路由
- RAG 知识库：PostgreSQL+pgvector 或 Elasticsearch，BM25+向量+RRF 混合检索
- HITL 审批、OIDC SSO、RBAC 与多用户沙箱隔离

## 适用场景

- 企业内统一入口承载多个业务智能体与知识库问答
- 将智能体接入飞书/钉钉/微信等内部渠道并支持多用户绑定
- 私有化部署，模型走自建 OpenAI 兼容网关、状态落自有数据库
- 对工具调用配置人工审批与用户追问流程

## 场景标签

`Agent 框架` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L6:  一个 FastAPI 进程同时提供 AG-UI 运行时、知识库、技能、渠道接入与前端界面
> L27: DeepClaw 把「智能体运行时」和「周边工程」收敛成一个可直接部署的服务：浏览器与 IM 渠道走同一套
> L168: |智能体|LangGraph, LangChain, DeepAgents, ag-ui-langgraph|

## 星数曲线

```mermaid
xychart-beta
    title "shell-nlp/deepclaw 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-27"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-28 16 → 2026-12-27 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `9e71ee4c2192` · [字段定义](../../DATASET.md)*
