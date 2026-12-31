# redis-developer/workshop-agent-memory-semantic-cache-trip-planning-langgraph

⭐ 4 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/redis-developer/workshop-agent-memory-semantic-cache-trip-planning-langgraph) · [官网](https://workshop-agent-memory-semantic-cache.vercel.app?user=ashwin) · 组织维护

**教开发者为行程规划 Agent 加记忆与语义缓存的工作坊**

Redis 官方的动手教程仓库：围绕一个行程规划 Agent，通过 7 个练习依次实现工作记忆（保存并回读会话消息）、长期记忆（模型决定或代码决定地存储与检索旅客偏好）以及 RedisVL 语义缓存（相似问题命中缓存时跳过 LLM 调用）。应用基于 LangGraph、FastAPI 和 OpenAI 构建，地点与天气通过 Google Maps MCP server 获取，记忆与缓存均存于 Redis。运行方式有 Docker、GitHub Codespaces 或本地 uv 三选一，练习文件可在 JupyterLab 中逐格运行，并提供 ./solve 命令获取各步骤成品代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个练习覆盖会话记忆、长期记忆存取与语义缓存
- 长期记忆支持 semantic/episodic 类型与按主题的语义检索
- 语义缓存按问题含义匹配，命中时跳过 Agent 与 LLM 调用
- 每步附 Show solution 代码块与 ./solve 命令可自动覆盖文件

## 适用场景

- 学习如何给 LangGraph Agent 加会话与长期记忆
- 为重复率高的问答场景搭建语义缓存以减少调用
- 了解 Redis Agent Memory 服务的创建与接入流程

## 场景标签

`教程课程` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: You will give a trip-planning agent two kinds of memory: what was said in this conversation, and what it should reme
> L134: You spend your time on the memory code. The rest of the app is already written. The app you start with has no memo

## 星数曲线

```mermaid
xychart-beta
    title "redis-developer/workshop-agent-memory-semantic-cache-trip-planning-langgraph 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `11b553873567` · [字段定义](../../DATASET.md)*
