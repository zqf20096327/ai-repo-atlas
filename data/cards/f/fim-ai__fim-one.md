# fim-ai/fim-one

⭐ 1,595 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/fim-ai/fim-one) · [官网](https://one.fim.ai) · 组织维护 · 中文 README

**面向全球化×中国企业的自托管 agent 平台，统一连接各类系统**

将企业已有的系统（ERP/CRM/数据库、全球 SaaS 与中国栈如飞书/企业微信/钉钉/达梦/人大金仓）接入同一 agent 核心的平台。提供三种交付形态：独立助手、嵌入宿主系统的 Copilot、中央 Hub。核心机制包括 LLM 运行时生成 DAG 执行计划、ReAct 推理循环、Hook 系统在 LLM 循环外做敏感工具调用的人工审批、三层内容护栏、RAG 管线、市场与多租户管理。Docker 部署或本地开发运行，通过 OpenAI 兼容接口配置任意 LLM。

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

- 三种交付形态（Standalone/Copilot/Hub）共用同一 agent 核心
- 运行时 LLM 生成 DAG 计划，asyncio 并发执行并自动重规划
- Hook 系统实现敏感工具调用的人工审批卡（聊天内或飞书群）
- 数据库连接器覆盖达梦、KingbaseES、瀚高等中国国产数据库

## 适用场景

- 让企业内分散的 ERP/CRM/IM 系统通过一个 agent 统一调度
- 部署需人工审批敏感操作的企业级 agent
- 搭建跨全球 SaaS 与中国办公栈的自动化工作流

## 场景标签

`工作流自动化` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: **All-in-One Agent Platform for Global × China Enterprises.**
> L26: Global enterprises run a sprawl of systems that don't talk to each other — ERP, CRM, OA, HR, finance, databases, IM
> L166: FIM One works with **any OpenAI-compatible provider**:

## 星数曲线

```mermaid
xychart-beta
    title "fim-ai/fim-one 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1589 --> 1596
    line [1590, 1591, 1592, 1593, 1594, 1595, 1595]
```

2026-11-30 1,590 → 2026-12-29 1,595（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dc3c40ab7fb9` · [字段定义](../../DATASET.md)*
