# GroundedCoreAI/nexusdesk

⭐ 199 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/GroundedCoreAI/nexusdesk) · [官网](https://groundedcoreai.github.io/nexusdesk/) · 组织维护 · 中文 README

**给企业用的自托管 AI 员工/智能体运营平台**

开源可自托管的企业 AI 运营平台，以"AI 员工"为执行单元：内置基于 LangGraph 的 ReAct 异步循环运行时，配套 Harness 工程层提供任务管理、权限约束、人机协作与审计。扩展架构覆盖模型网关、工具接入、知识检索（关键词+可选 Milvus）、记忆策略与消息渠道。首个完整参考应用为 AI 客服，预装 4 个服务应用示例、9 套行业案例（9 知识库/18 Agent 草稿/36 文档）与 8 个示例 Skill。默认部署仅需 Docker 与 PostgreSQL。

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

- 基于 LangGraph 的异步 ReAct Agent 运行时与执行记录
- Harness 工程层：任务管理、权限约束、人机协作与审计
- 模型网关统一管理 Chat/Embedding/Rerank/OCR/语音模型连接
- Quickstart 预装 4 个服务应用示例与 9 套行业案例数据

## 适用场景

- 自托管搭建企业 AI 客服，接工单与人工接管
- 把企业知识库接入 Agent 做问答与检索
- 通过工具接入对接业务 API 让 Agent 执行任务
- 需要执行记录与审计的 Agent 生产运行环境

## 场景标签

`Agent 框架` `模型网关` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L145: The runtime owns the agent execution lifecycle and gives the business applications above it a
> L150: |Agent configuration and execution|Configure, publish, and roll back agents; run reasoning and tool calls through 
> L163: |Model gateway|Centrally manage connections and versioned profiles for Chat, Embedding, Rerank, OCR, and speech mo

## 星数曲线

```mermaid
xychart-beta
    title "GroundedCoreAI/nexusdesk 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-25", "2026-11-27", "2026-11-30"]
    y-axis "stars" 87 --> 210
    line [112, 122, 127, 135, 145, 154, 97, 197, 198, 200, 199, 199]
```

2026-10-28 112 → 2026-11-30 199（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `60914e3bde60` · [字段定义](../../DATASET.md)*
