# tridz-dev/huf

⭐ 130 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/tridz-dev/huf) · [官网](https://huf.ai/) · 组织维护

**团队与应用的自托管多智能体 AI 基础设施层**

构建于 Frappe 框架之上的自托管 AI 基础设施，提供带作用域记忆与权限的智能体系统、可视化流程编排（React Flow 与 HITL 审批门）、代码执行沙箱（本地/venv/SSH/Docker）、知识接地（BM25 全文检索、ChromaDB、pgvector）以及面向 Gmail/Telegram/Slack/WhatsApp/Webhook 的多通道网关。面向需要在自有服务器上运行 AI 能力的团队与产品开发者，支持云与本地模型接入、事件触发自动化、MCP 集成与执行审计。要求通过 bench 命令升级迁移，README 注明项目处于活跃开发中。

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

- 多后端知识检索：SQLite FTS5 BM25、ChromaDB、pgvector
- 可插拔执行环境：本地 Python、隔离 venv、SSH、Docker 容器
- 带 Human-in-the-Loop 审批门的可视化流程编排
- 多通道网关接入 Gmail、Telegram、Slack、WhatsApp 与 Webhook

## 适用场景

- 为 Frappe/ERPNext 产品搭建后端 AI 引擎
- 构建基于公司文档与 ERP 数据的内部问答系统
- 编排带审批环节的多步骤业务自动化流程
- 在应用内嵌入带权限控制的 AI 助手

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: HUF is a complete, self-hosted AI layer built on open standards. It gives teams everything needed to create intellig
> L54: |**Universal AI Access**|Connect to major cloud providers or local models — with unified routing and open-router fr
> L69: Use HUF as the **backend AI engine** for products that need intelligence, automation, execution sandboxing, and int

## 星数曲线

```mermaid
xychart-beta
    title "tridz-dev/huf 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-20", "2026-12-25", "2026-12-27"]
    y-axis "stars" 127 --> 131
    line [129, 128, 129, 128, 129, 130, 130]
```

2026-11-28 129 → 2026-12-27 130（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `852d56533a54` · [字段定义](../../DATASET.md)*
