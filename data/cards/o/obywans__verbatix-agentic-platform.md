# obywans/verbatix-agentic-platform

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/obywans/verbatix-agentic-platform) · [官网](https://obywans.github.io/verbatix-agentic-platform/) · 个人维护

**企业 agent 编排平台：权限、审批、RAG 与评测**

面向企业场景的后端加轻量 Web UI 的 agent 编排平台：agent 只能调用白名单内工具并访问被授权的文档集合，双重强制校验并将拒绝调用写入审计日志；高风险工具与工作流步骤进入人工审批暂停，跨 worker 可恢复；每次运行保留执行日志，按 agent 运行评测套件在仪表盘报告成功率、延迟与 token 用量。工具含 http_get、pgvector RAG 的 doc_search 与 calculator，支持 MCP 工具发现与多角色权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具白名单双重强制校验与审计日志
- requires_approval 工具触发人工审批并可恢复运行
- pgvector RAG 检索带引用，嵌入模型内置于镜像
- 按 agent 的评测套件报告成功率/延迟/token

## 适用场景

- 企业内部部署受权限约束的 AI 助手服务
- 高风险工具调用需人工审批后再执行的流程
- 对每个 agent 做回归评测与运行审计

## 场景标签

`AI 助手` `模型评测` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A backend and light web UI for running enterprise agents under explicit permissions. An agent can call only the tool
> L11: **What it does:** A control room for AI assistants that do work for a company. Each assistant can use only the tool
> L133: ## AI platforms

## 星数曲线

```mermaid
xychart-beta
    title "obywans/verbatix-agentic-platform 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `134e7bc869c5` · [字段定义](../../DATASET.md)*
