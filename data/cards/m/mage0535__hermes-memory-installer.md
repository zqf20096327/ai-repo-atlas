# mage0535/hermes-memory-installer

⭐ 211 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mage0535/hermes-memory-installer) · [官网](https://github.com/mage0535/Knowledge-and-Memory-Management) · 个人维护 · 中文 README

**给 AI Agent 外挂持久记忆的 sidecar：归档会话并分层召回**

以 sidecar 形式部署在 AI Agent 旁的外部记忆系统，不修改 Agent 本体：读取 AGENT_HOME 下的 state.db 与会话文件，归档到 gbrain 与会话搜索索引，按热/温/冷/精选知识四层生成召回上下文注入后续轮次，并通过健康检查、验收检查、OpenMetrics 指标与 Grafana 面板使归档/召回/压缩的失效可见。安装脚本部署 43 个 Python 脚本，支持交互/非交互与中英双语输出。运行依赖 Python 3.9+、PostgreSQL 16+（pgvector）以及独立运行的 Hindsight 与 gbrain 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent-agnostic 安装流程，通过 AGENT_HOME 数据边界兼容多种 Agent
- hot/warm/cold/curated 知识四层召回，精选 markdown 笔记参与检索
- 无嵌入模型时可经 FTS5 会话搜索、Hindsight、gbrain 关键词检索
- 43 个脚本含告警队列、webhook 转发（Slack/飞书/钉钉/Telegram）与 SLO 汇总

## 适用场景

- 让长期运行的 Agent 跨会话保留项目上下文
- 监控归档、召回、压缩等记忆任务是否静默失效
- 把项目 playbook/wiki 纳入 Agent 可召回的知识层
- 为多 Agent 环境搭建统一的外挂记忆与可观测设施

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L20: Memory Sidecar is an external memory system that runs next to an AI agent without patching the agent itself. It rea
> L24: - agent-agnostic install flow driven by `AGENT_HOME`
> L76: - Hindsight running and reachable (`HINDSIGHT_URL`, default `http://localhost:8890`)

## 星数曲线

```mermaid
xychart-beta
    title "mage0535/hermes-memory-installer 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-07", "2026-12-16", "2026-12-24"]
    y-axis "stars" 207 --> 212
    line [208, 209, 210, 211, 211]
```

2026-11-25 208 → 2026-12-24 211（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2bc30d567781` · [字段定义](../../DATASET.md)*
