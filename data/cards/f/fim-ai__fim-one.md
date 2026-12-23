# fim-ai/fim-one

⭐ 1,593 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/fim-ai/fim-one) · [官网](https://one.fim.ai) · 组织维护 · 中文 README

**面向全球×中国企业的一体化自托管 Agent 编排平台**

自托管（source-available）的企业级 agent 平台，将已有系统（全球 SaaS 与中国栈：飞书、企业微信、钉钉、达梦、人大金仓等）通过统一 agent core 接入。提供 Standalone 助手、嵌入式 Copilot、Hub 集中编排三种模式；核心机制包括 LLM 生成的动态 DAG 规划、ReAct 循环、LLM 环路外运行的 Hook 审批系统、RAG 管线、市场与多租户管理。Docker 快速启动，支持任意 OpenAI 兼容 LLM 提供商；云托管版为 Early access。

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

- 三种交付模式：Standalone 助手、嵌入式 Copilot、Hub 集中编排
- 运行时动态 DAG 规划与 ReAct 推理循环，自动重规划
- LLM 环路外的 Hook 系统实现敏感工具调用的人工审批
- 接入中国数据库（达梦、KingbaseES、瀚高）与飞书审批卡片

## 适用场景

- 把 ERP/CRM/IM 等分散系统统一接到一个 agent 平台编排
- 需要自托管并对数据驻留有要求的企业部署 AI 助手
- 为敏感工具调用配置群内人工审批流程
- 用测试集对 agent 做并行评测（评测中心）

## 场景标签

`Agent 框架` `AI 助手` `模型网关` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L26: Global enterprises run a sprawl of systems that don't talk to each other — ERP, CRM, OA, HR, finance, databases, IM
> L32: |**Hub**|Central AI orchestration across all connected systems|Portal / API|
> L109: - **Any system, one pattern** — Connect APIs, databases, MCP servers. Actions auto-register as agent tools with au

## 星数曲线

```mermaid
xychart-beta
    title "fim-ai/fim-one 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1588 --> 1594
    line [1589, 1590, 1591, 1592, 1593, 1593]
```

2026-11-24 1,589 → 2026-12-23 1,593（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3bb6e3b8d19a` · [字段定义](../../DATASET.md)*
