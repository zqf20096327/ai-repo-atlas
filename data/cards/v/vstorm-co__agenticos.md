# vstorm-co/agenticos

⭐ 1,005 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/vstorm-co/agenticos) · [官网](https://vstorm-co.github.io/vstormos-landing/) · 组织维护

**企业自托管 AI agent 平台：自建服务器上构建、运行与治理代理**

开源 Apache-2.0 的自托管企业 agent 平台：团队在浏览器中编写指令、选模型、开启工具来配置 agent，连接公司文档与应用，并发布到 Slack、Teams、Discord、Telegram、网站组件或 API。管理侧提供预算、审批、审计与权限控制。运行于自有基础设施（Docker Compose），支持 28 个模型提供商包括本地 Ollama/vLLM；底层用 Pydantic AI、FastAPI、PostgreSQL+pgvector 与 Next.js；提供 4,700+ MCP 服务器接入与可视化 Workflow 画布。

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

- 浏览器内构建、测试并发布 agent，支持共享聊天、RAG 与技能
- 接入 4,700+ MCP 服务器，可细粒度控制每个 agent 可调用的工具
- 管理员预算、审批与审计日志；每次运行均被记录
- 自身可作为 MCP 服务器，供 Claude Code、Codex、Cursor 等调用

## 适用场景

- 企业搭建自有内部 AI agent 层，替代按席位付费的云端助手
- IT/安全团队对 AI agent 实施数据主权、预算与审批管控
- 把报告、支持答复、合同检查等重复性文档工作交给 agent
- 通过可视化 Workflow 编排跨 SaaS 工具的业务流程

## 场景标签

`AI 助手` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Open-source, self-hosted AI agent platform for your company's AI teammates.
> L182: **AgenticOS is an open-source (Apache-2.0), self-hosted layer for building, sharing and governing AI agents across
> L186: It runs on your own infrastructure with Docker Compose and works with 28 model providers, including your ChatGPT s

## 星数曲线

```mermaid
xychart-beta
    title "vstorm-co/agenticos 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 187 --> 1079
    line [261, 267, 270, 318, 364, 406, 424, 429, 438, 642, 720, 795, 874, 896, 914, 921, 934, 946, 957, 966, 973, 979, 984, 988, 1005, 1005]
```

2026-11-12 261 → 2026-12-11 1,005（+744）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c15de4c165a1` · [字段定义](../../DATASET.md)*
