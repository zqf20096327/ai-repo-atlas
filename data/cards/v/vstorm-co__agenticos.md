# vstorm-co/agenticos

⭐ 1,131 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/vstorm-co/agenticos) · [官网](https://agenticos.co) · 组织维护

**企业自托管 AI agent 平台：自建、共享并治理公司的 AI 队友**

面向企业的开源（Apache-2.0）自托管 agent 平台：团队在浏览器中配置 agent 的指令、模型与工具，接入公司文档（RAG）与 4,700+ MCP 服务器，发布到网页聊天、Slack、Teams、Discord、网站组件或 API。管理机制包括按 agent 的工具与文件权限、预算、人工审批和全程审计日志。基于 Pydantic AI、FastAPI、PostgreSQL/pgvector 与 Next.js，用 Docker Compose 在自有基础设施运行，支持 28 家模型供应商。桌面应用可连接服务器，提供 macOS/Windows/Linux 安装包。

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

- 自托管运行，数据、向量与可选本地模型留在自有基础设施
- 4,700+ MCP 服务器接入与按 agent 的工具调用控制
- 预算、审批与审计日志等治理机制
- 支持 28 家模型供应商，含通过 Ollama 与 vLLM 接入的本地模型

## 适用场景

- 为公司搭建内部 AI agent 层并保留数据主权
- 团队共享 agent 处理报告、支持答复、合同检查等重复工作
- IT 与安全团队为 AI agent 配置预算、审批与审计
- 非技术同事通过浏览器控制台使用工程师扩展的 agent

## 场景标签

`AI 助手` `RAG` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L180: **AgenticOS is an open-source (Apache-2.0), self-hosted layer for building, sharing and governing AI agents across
> L184: It runs on your own infrastructure with Docker Compose and works with 28 model providers, including your ChatGPT s

## 星数曲线

```mermaid
xychart-beta
    title "vstorm-co/agenticos 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 950 --> 1144
    line [966, 973, 979, 984, 988, 1005, 1010, 1018, 1023, 1028, 1035, 1039, 1057, 1068, 1071, 1074, 1077, 1081, 1090, 1094, 1098, 1101, 1102, 1115, 1125, 1128, 1128]
```

2026-12-04 966 → 2027-01-02 1,128（+162）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6a773ee7d355` · [字段定义](../../DATASET.md)*
