# softmaxdata/engram

⭐ 53 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/softmaxdata/engram) · [官网](https://engram.so) · 个人维护

**面向 AI agent 的类脑上下文数据库服务器**

Engram 以独立服务器形式在 AI agent 与知识图谱之间提供持久化记忆：将原始文本经 Reflector LLM 提取为原子 bullet，存入带边与 schema 的概念图；读取（materialize）时按核心记忆、意图锚点、schema、相关性×显著度×新近度排序的 bullet 及工作示例组装上下文，并按目标模型格式渲染。机制包括 delta 操作防上下文坍缩、再巩固强化回路、MMR 去重、≤512 token 核心记忆、可选有效性门。存储支持 SQLite 与 PostgreSQL+pgvector，提供 Python SDK、CLI、MCP 端点与 Claude Code/LangGraph 集成。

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

- commit/materialize 双操作与原子 delta 变更（审计+回滚）
- 基于再巩固的强化回路：有用的 bullet 增强、无用的衰减
- Claude Code hooks 自动记忆与团队共享 playbook（link/pack）
- SQLite 或 PostgreSQL+pgvector 存储，Docker Compose 启动

## 适用场景

- 让 agent 跨会话保留并持续改进项目上下文
- 在 Claude/GPT/Gemini 等不同模型间迁移共享记忆
- 团队维护共享 playbook 供多个项目召回
- 为 LangGraph 等框架 agent 提供记忆后端

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A brain-inspired, portable context database for AI agents.**
> L51: Engram is a **server** that sits between your AI agents and a knowledge graph. Your agents talk to Engram over HTTP

## 星数曲线

```mermaid
xychart-beta
    title "softmaxdata/engram 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 48 --> 54
    line [49, 50, 49, 51, 52, 53, 53]
```

2026-12-02 49 → 2026-12-31 53（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9cd5064c6a14` · [字段定义](../../DATASET.md)*
