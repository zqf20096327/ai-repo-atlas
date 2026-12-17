# fim-ai/fim-one

⭐ 1,591 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/fim-ai/fim-one) · [官网](https://one.fim.ai) · 组织维护 · 中文 README

**面向全球化×中国企业的一体化 agent 平台，自托管接入任意 LLM**

FIM One 是一个 source-available 的 agent 平台，通过统一的 agent core 把企业已有系统（API、数据库、MCP 服务器）接入为 agent 工具，提供 Standalone / Copilot / Hub 三种交付模式。核心机制包括运行时 LLM 生成的动态 DAG 规划、ReAct 循环、LLM 循环外的 Hook 系统做敏感操作审批、三层内容护栏、RAG 管道（Jina embedding + LanceDB）、多租户与市场模块。支持任意 OpenAI 兼容 provider。Docker 快速启动，也可本地开发运行（Python 3.11+/Node 18+）。另有 cloud.fim.ai 托管版（标注 Early access）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任意 OpenAI 兼容 LLM 接入，含本地 Ollama
- 动态 DAG 规划、ReAct agent 与自动路由两种执行模式
- 数据库连接器覆盖 PostgreSQL/MySQL 及达梦、人大金仓等中国数据库
- Hook 系统在 LLM 循环外做审批、审计与限流；三层内容护栏

## 适用场景

- 把企业 ERP/CRM/IM 系统统一接到一个 agent core 做编排
- 需要人审批敏感工具调用的企业 agent 落地
- 搭建覆盖全球 SaaS 与中国技术栈的跨区自动化
- 自托管部署多租户 AI 助手并配置 RAG 知识库

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: Global enterprises run a sprawl of systems that don't talk to each other — ERP, CRM, OA, HR, finance, databases, IM
> L106: - **Three delivery modes** — Standalone assistant, embedded Copilot, or central Hub; same agent core.
> L164: FIM One works with **any OpenAI-compatible provider**:

## 星数曲线

```mermaid
xychart-beta
    title "fim-ai/fim-one 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-12-02", "2026-12-17"]
    y-axis "stars" 1585 --> 1592
    line [1586, 1588, 1589, 1590, 1591, 1591]
```

2026-11-18 1,586 → 2026-12-17 1,591（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `202d3b04f612` · [字段定义](../../DATASET.md)*
