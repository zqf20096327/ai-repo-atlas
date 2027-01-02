# bagofwords1/bagofwords

⭐ 468 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/bagofwords1/bagofwords) · [官网](https://bagofwords.com) · 组织维护

**开源 agentic 数据分析平台：用自然语言查询和分析企业数据**

BOW 将任意 LLM 连接到企业数据，为每个 agent 配置独立的数据、工具、凭证、指令和权限，使分析从对话扩展到报告、仪表盘、定时任务和消息渠道。核心机制包括 text2sql 查询生成、自动更新缓存加速分析查询、evals 驱动的自我改进循环、LLM-as-judge 可观测性评分，以及 MCP 网关治理。通过 Docker 部署，支持 SQLite 默认或 PostgreSQL 后端，企业版提供 SSO、RBAC 与审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 拥有独立的数据、工具、凭证、指令与权限配置
- evals 驱动的自我改进循环：失败时起草指令修改并重跑测试
- 自动更新缓存加速分析查询，管理员可按表或查询选择缓存
- LLM-as-judge 评分与全链路可观测性（消息、查询、延迟、成本）

## 适用场景

- 用自然语言对数据库和数仓提问并生成报告仪表盘
- 定时或事件触发（webhook）运行数据调查任务
- 在 Teams/Slack/Excel 等渠道中获得治理下的数据分析
- 通过 MCP 客户端（如 Claude Code）无头运行分析 agent

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: ## The open-source agentic analytics platform
> L98: BOW sits between your models, enterprise data, tools, and channels. It builds a governed analysis context for each 

## 星数曲线

```mermaid
xychart-beta
    title "bagofwords1/bagofwords 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-17", "2027-01-02"]
    y-axis "stars" 464 --> 469
    line [465, 466, 468, 468]
```

2026-12-04 465 → 2027-01-02 468（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4270e9fb743a` · [字段定义](../../DATASET.md)*
