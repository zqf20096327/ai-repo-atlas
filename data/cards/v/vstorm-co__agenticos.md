# vstorm-co/agenticos

⭐ 1,115 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/vstorm-co/agenticos) · [官网](https://agenticos.co) · 组织维护

**企业自托管 AI agent 平台：构建、运行并治理团队共享的智能体**

开源（Apache-2.0）自托管 AI agent 平台，团队在浏览器中通过配置指令、选择模型和启用工具来构建 agent，连接公司文档（RAG）与应用（4,700+ MCP 服务器），并发布到 web chat、Slack、Teams、Discord、Telegram、网站组件或 API。管理员可控制使用权限、预算、审批与审计日志，每次运行均被记录。基于 Pydantic AI 运行，技术栈为 FastAPI、PostgreSQL+pgvector 与 Next.js，用 Docker Compose 部署在自有基础设施上，支持 28 家模型提供商，包括 ChatGPT 订阅和通过 Ollama/vLLM 的本地模型。定位为企业内部 AI agent 层。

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

- 浏览器内配置并共享 agent，含预算、审批与审计日志
- 接入 4,700+ MCP 服务器（Notion、GitHub、Jira 等）
- 支持 28 家模型提供商，含 Ollama/vLLM 本地模型
- agent 可委托任务给 Claude Code 或 Codex，自身也可作为 MCP server 被调用

## 适用场景

- 搭建公司自有的内部 AI agent 层，替代厂商云中的按席位助手
- 对文档与工具的重复性工作：报告、支持答复、合同审查、数据分析
- IT/安全团队需要数据主权、公司登录、预算与审计的场景
- 通过 Slack/Teams/Discord/网站组件发布供同事使用的 agent

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L174: **AgenticOS is an open-source (Apache-2.0), self-hosted layer for building, sharing and governing AI agents across
> L178: It runs on your own infrastructure with Docker Compose and works with 28 model providers, including your ChatGPT s
> L193: 28 model providers · 4,700+ MCP gallery entries · shared chat and Projects · visual workflows and virtual tables ·

## 星数曲线

```mermaid
xychart-beta
    title "vstorm-co/agenticos 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 916 --> 1133
    line [934, 946, 957, 966, 973, 979, 984, 988, 1005, 1010, 1018, 1023, 1028, 1035, 1039, 1057, 1068, 1071, 1074, 1077, 1081, 1090, 1094, 1098, 1101, 1102, 1115]
```

2026-12-01 934 → 2026-12-30 1,115（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `603e5248043d` · [字段定义](../../DATASET.md)*
