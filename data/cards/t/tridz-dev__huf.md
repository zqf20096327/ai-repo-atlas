# tridz-dev/huf

⭐ 129 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/tridz-dev/huf) · [官网](https://huf.ai/) · 组织维护

**团队自托管的多智能体 AI 基础设施层**

基于 Frappe 框架构建的自托管 AI 层：组织内可创建带工具、知识库与作用域记忆的智能体，通过可视化流程编排多步工作流，支持 SSH/venv/Docker 等可插拔代码执行沙箱，并接入 Gmail、Telegram、Slack、WhatsApp、Webhook 等多通道网关。知识检索支持 FTS5 BM25、ChromaDB、pgvector 多后端，提供逐次运行的 LLM 成本核算、执行审计追踪与基于角色的权限治理。面向需要在自有服务器上运行并保留数据所有权的团队，处于活跃开发中的 beta 阶段，升级需执行 bench migrate。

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

- 多智能体系统：智能体链式协作、作用域持久记忆与角色权限门控
- 可插拔执行沙箱：本地 Python、隔离 venv、SSH 或 Docker 容器，含 AST 检查与导入白名单
- 混合检索（FTS5 BM25 + ChromaDB + pgvector）与 RAG 引用、重排序
- 多通道网关（Gmail/Telegram/Slack/WhatsApp/Webhook）与事件、定时、Webhook 触发系统

## 适用场景

- 为 Frappe/ERPNext 产品搭建后端 AI 引擎与内嵌副驾
- 构建基于公司文档与 ERP 数据的内部知识问答系统
- 编排带人工审批门控的多步业务自动化流程
- 通过 Telegram/Slack 等渠道对接面向员工的智能助手

## 场景标签

`多智能体` `工作流自动化` `RAG` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source AI infrastructure for any app. Build multi-agent solutions, automate AI-driven deterministic workflows
> L45: HUF is the **core AI infrastructure layer** inside an organization or product, not a surface-level chatbot or a sin
> L51: |**Universal AI Access**|Connect to major cloud providers or local models — with unified routing and open-router fr

## 星数曲线

```mermaid
xychart-beta
    title "tridz-dev/huf 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-20", "2026-12-21"]
    y-axis "stars" 127 --> 130
    line [128, 129, 128, 129, 128, 129, 129]
```

2026-11-22 128 → 2026-12-21 129（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `65d7958bfdfb` · [字段定义](../../DATASET.md)*
