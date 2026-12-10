# vstorm-co/agenticos

⭐ 1,005 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/vstorm-co/agenticos) · [官网](https://vstorm-co.github.io/vstormos-landing/) · 组织维护

**企业自托管的 AI agent 平台：构建、运行并治理公司 AI 队友**

面向公司的开源自托管层：团队在浏览器中通过写指令、选模型、开工具来配置 agent，连接公司文档与应用后发布到网页聊天、Slack、Teams、Discord、Mattermost、Telegram、WhatsApp、网站挂件或 API。管理员控制使用权限、支出预算与需人工审批的操作，每次运行留有审计记录；共享聊天室内同事与 agent 协同，agent 可将编码任务交给 Claude Code 或 Codex。基于 Pydantic AI 与 FastAPI、PostgreSQL/pgvector、Next.js 构建，以 Docker Compose 部署，支持 28 家模型提供商包括本地 Ollama/vLLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内构建、发布 agent，共享聊天室中人与 agent 协同
- 接入 4,700+ MCP 服务器，并可作为 MCP server 供 Claude Code/Codex/Cursor 调用
- 预算、审批、审计记录三层治理机制
- Docker Compose 自托管，支持 28 家模型提供商与本地模型

## 适用场景

- 为公司搭建内部 AI agent 层并自持数据主权
- 让团队在共享聊天中与 agent 协作完成报告、支持问答、合同检查
- IT/安全团队需要对 AI agent 的预算、审批与审计

## 场景标签

`AI 助手` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Open-source, self-hosted AI agent platform for your company's AI teammates.
> L174: **AgenticOS is an open-source (Apache-2.0), self-hosted layer for building, sharing and governing AI agents across
> L178: It runs on your own infrastructure with Docker Compose and works with 28 model providers, including your ChatGPT s

## 星数曲线

```mermaid
xychart-beta
    title "vstorm-co/agenticos 星数(近 26 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 182 --> 1079
    line [256, 261, 267, 270, 318, 364, 406, 424, 429, 438, 642, 720, 795, 874, 896, 914, 921, 934, 946, 957, 966, 973, 979, 984, 988, 1005]
```

2026-11-11 256 → 2026-12-10 1,005（+749）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d410f30b679b` · [字段定义](../../DATASET.md)*
