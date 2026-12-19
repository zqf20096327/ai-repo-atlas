# fim-ai/fim-one

⭐ 1,592 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/fim-ai/fim-one) · [官网](https://one.fim.ai) · 组织维护 · 中文 README

**面向全球×中国企业的自托管一体化 AI agent 平台**

将企业已有系统（ERP、CRM、数据库、IM 等）接入统一 agent 核心的自托管平台，提供 Standalone 助手、嵌入式 Copilot、中央 Hub 三种交付模式。核心机制包括运行时 LLM 动态 DAG 规划、ReAct 循环、Hook 系统的 LLM 循环外敏感操作审批、连接器自动注册为工具、RAG 管线（Jina 嵌入 + LanceDB）与评测中心。支持任意 OpenAI 兼容 LLM 提供方，Docker 部署，另提供托管云版本（Early access）。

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

- 连接 API/数据库/MCP 服务器并自动注册为 agent 工具
- 运行时 LLM 动态 DAG 规划，独立步骤并行执行并自动重规划
- Hook 系统在 LLM 循环外强制执行敏感工具调用的人工审批
- 多租户 JWT 认证、市场、Stripe 计费与评测中心

## 适用场景

- 把飞书、企业微信、钉钉与全球 SaaS 接入同一个 agent 核心
- 通过自然语言查询 PostgreSQL/MySQL 及国产数据库
- 为敏感工具调用配置群内人工审批卡片的合规流程
- 自托管部署企业级 AI 助手并按租户隔离管理

## 场景标签

`Agent 框架` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L26: Global enterprises run a sprawl of systems that don't talk to each other — ERP, CRM, OA, HR, finance, databases, IM
> L166: FIM One works with **any OpenAI-compatible provider**:

## 星数曲线

```mermaid
xychart-beta
    title "fim-ai/fim-one 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-02", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1588 --> 1593
    line [1589, 1590, 1591, 1592, 1592]
```

2026-11-20 1,589 → 2026-12-19 1,592（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `286965d358ee` · [字段定义](../../DATASET.md)*
