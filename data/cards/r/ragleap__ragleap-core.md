# ragleap/ragleap-core

⭐ 33 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ragleap/ragleap-core) · [官网](https://ragleap.com) · 个人维护

**自托管 AI 员工平台：企业可审批的自动化员工**

RagLeap Core 是自托管 AI 员工平台的开源引擎：50 个角色型 AI 员工（9 个通用角色加 37 个垂直角色），默认审批门控，可在自有服务器上从自有文档回答问题，并在用户批准后发送邮件/Slack/webhook、更新 HubSpot、创建日历事件、运行无网络沙箱工具。支持 Ollama 全本地运行或 20 家具名提供商及 OpenAI 兼容端点，附 AI Office 仪表盘、token 预算、审计日志与调度检查。主体为 Docker 一键安装，另有 PyPI/Maven/npm 多语言子包（RAG、图检索、工具、语音、运维）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 50 个角色型 AI 员工，含三角色审阅面板与引用来源的 AI Researcher
- 审批门控自主模式：off（默认）/semi/full，敏感角色永不完全自主
- Graph RAG 与可插拔向量后端（Chroma、LanceDB、Redis、Upstash、OpenSearch）
- 提供 Python/Java/npm 多语言包与 Helm/Kubernetes 部署清单

## 适用场景

- 在自有服务器上部署基于企业文档回答的 AI 员工
- 让 AI 员工在人工审批后自动处理邮件、CRM 与日程操作
- 用 Ollama 全本地运行以避免数据离开本机
- 用 Helm 图表将整套平台部署到 Kubernetes

## 场景标签

`工作流自动化` `RAG` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L63: RagLeap Core is the open-source engine behind RagLeap — a self-hosted AI employee platform: AI employees that ask b
> L65: **50 role-based AI Employees:** 9 core generalist roles (AI Manager, Secretary, CEO, Sales, Support, HR, Finance, M
> L75: - Can run fully local with Ollama for chat and embeddings (small models on a CPU are slower and less accurate than 

## 星数曲线

```mermaid
xychart-beta
    title "ragleap/ragleap-core 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 23 --> 34
    line [24, 25, 26, 27, 28, 32, 31, 32, 33, 33]
```

2026-11-23 24 → 2026-12-22 33（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `88cb6dd1fd44` · [字段定义](../../DATASET.md)*
