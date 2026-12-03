# timescale/memory-engine

⭐ 43 · TypeScript · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/timescale/memory-engine) · [官网](https://memory.build) · 组织维护

**为 AI 编码 agent 提供基于 PostgreSQL 的持久化记忆层**

以 MCP server 形式运行的 agent 记忆系统：agent 通过 stdio 连接后获得 10 个创建、搜索、管理记忆的工具。记忆用树路径组织、元数据打标，支持语义（pgvector）、关键词（BM25）及混合检索（RRF 融合），数据全部存于 PostgreSQL，并配套 me CLI 完成登录、会话捕获、导入 Claude 会话与 git 历史等操作。官方托管服务对非 tigerdata 邮箱关闭，外部访问 2026-11-30 截止；可用 Docker Compose 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 向 agent 暴露 10 个记忆管理工具
- 三种检索模式：语义、BM25 关键词、RRF 混合
- 记忆以树路径分层组织并支持作用域访问授权
- 支持 Docker Compose 自托管后端

## 适用场景

- 让编码 agent 跨会话记住项目知识与决策
- 为团队沉淀可检索、可授权的项目知识库
- 导入并检索过往 Claude 会话与 git 历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Memory Engine gives AI coding agents a persistent memory layer they can read from and write to via MCP. Memories are
> L50: Memory Engine runs as an MCP server that AI agents connect to over stdio. Each agent gets 10 tools for creating, se

## 星数曲线

```mermaid
xychart-beta
    title "timescale/memory-engine 星数(近 7 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-26", "2026-12-03"]
    y-axis "stars" 36 --> 44
    line [38, 37, 39, 41, 42, 43, 43]
```

2026-10-31 38 → 2026-12-03 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `643791aeeba2` · [字段定义](../../DATASET.md)*
