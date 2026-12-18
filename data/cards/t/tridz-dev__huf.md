# tridz-dev/huf

⭐ 128 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/tridz-dev/huf) · [官网](https://huf.ai/) · 组织维护

**面向团队与应用的自托管多 Agent AI 基础设施**

基于 Frappe 框架的自托管 AI 层：提供多 Agent 系统（指令、角色权限、持久化记忆）、知识库与 RAG（FTS5 BM25、ChromaDB、pgvector）、代码执行沙箱（本地/venv/SSH/Docker）、可视化流程编排（含 HITL 审批）、多渠道网关（Telegram/Slack/WhatsApp/Gmail/Webhook）以及触发器、成本追踪与执行审计。定位为产品与组织内部的后端 AI 基础设施而非聊天机器人，数据保留在自有服务器上。当前处于 beta 阶段（beta.12），升级需 bench migrate。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持接入 Ollama、LM Studio 等 OpenAI 兼容本地端点与云厂商
- 可插拔执行环境：本地 Python、隔离 venv、SSH、Docker 容器
- 知识库支持 BM25、ChromaDB、pgvector 混合检索与引用
- 可视化流程编排（React Flow/XYFlow）与 Human-in-the-Loop 审批门

## 适用场景

- 为 Frappe/ERPNext 之上的 AI 产品提供后端 Agent 引擎
- 构建基于公司文档与 ERP 数据的内部角色助手
- 以多步流程加人工审批自动化业务系统间的操作
- 为 SaaS 产品内嵌 copilot 并控制成本与执行审计

## 场景标签

`多智能体` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: HUF is a complete, self-hosted AI layer built on open standards. It gives teams everything needed to create intellig
> L45: HUF is the **core AI infrastructure layer** inside an organization or product, not a surface-level chatbot or a sin
> L51: |**Universal AI Access**|Connect to major cloud providers or local models — with unified routing and open-router fr

## 星数曲线

```mermaid
xychart-beta
    title "tridz-dev/huf 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-18"]
    y-axis "stars" 127 --> 130
    line [128, 129, 128, 129, 128, 128]
```

2026-11-19 128 → 2026-12-18 128（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `515dee0965dd` · [字段定义](../../DATASET.md)*
