# tridz-dev/huf

⭐ 129 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/tridz-dev/huf) · [官网](https://huf.ai/) · 组织维护

**团队与应用的自托管多智能体 AI 基础设施平台**

基于 Frappe 框架的自托管 AI 层，提供多智能体构建与编排能力：带作用域记忆的 Agent 系统、多后端知识检索（FTS5 BM25、ChromaDB、pgvector）、可插拔代码执行沙箱（本地/venv/SSH/Docker）、React Flow 可视化流程构建器（含人工审批节点）、文档事件与定时触发器，以及接入 Gmail/Telegram/Slack/WhatsApp 的多通道网关。支持云端与本地模型，附技能与 Huf Apps 打包生态。面向在自有基础设施上构建智能体应用与内部 AI 平台的团队，当前处于 beta 阶段，升级需执行 bench migrate。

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

- 多后端知识检索：FTS5 BM25 全文、ChromaDB 向量、pgvector
- 可插拔执行沙箱：本地 Python、隔离 venv、SSH、Docker 容器
- React Flow 可视化流程构建器，内置 Human-in-the-Loop 审批门
- 多通道网关接入 Gmail/Telegram/Slack/WhatsApp 与 Webhook

## 适用场景

- 给 Frappe/ERPNext 业务系统添加智能体与自动化流程
- 搭建基于内部文档与 ERP 数据的企业内部问答助手
- 将 AI 能力作为后端引擎嵌入自己的 SaaS 产品
- 通过 Telegram/WhatsApp 等渠道触发并交付智能体任务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: HUF is a complete, self-hosted AI layer built on open standards. It gives teams everything needed to create intellig
> L49: |**Universal AI Access**|Connect to major cloud providers or local models — with unified routing and open-router fr

## 星数曲线

```mermaid
xychart-beta
    title "tridz-dev/huf 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 123 --> 130
    line [126, 124, 128, 129, 128, 129, 129]
```

2026-11-02 126 → 2026-12-05 129（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `f7d5d62776fd` · [字段定义](../../DATASET.md)*
