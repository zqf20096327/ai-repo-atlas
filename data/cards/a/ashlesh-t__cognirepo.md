# ashlesh-t/cognirepo

⭐ 17 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ashlesh-t/cognirepo) · [官网](https://ashlesh-t.github.io/cognirepo-site/) · 个人维护

**为 AI 编码代理提供本地持久记忆与代码上下文的 MCP 基础设施**

位于代码库与 AI 工具之间的本地层，提供 FAISS 语义记忆、事件日志、NetworkX/SQLite 知识图、AST 反向索引、用户行为画像、错误记录与会话历史，通过 36 个 MCP 工具供 Claude Code、Cursor、Gemini CLI 等客户端调用。索引与检索完全离线运行，无需 API key；产品本身不调用模型。README 给出自测基准：在 ≥15K LOC 的 Python 仓库上相对 grep+read 基线降低 token 用量，并说明小仓库、动态分发模式与深层 Go 代码库收益受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个 MCP 工具：符号查找、调用者追踪、语义检索、依赖图等
- 语义记忆+情景日志+知识图跨会话、跨工具持久化
- 完全本地运行，索引与 MCP 工具无需 API key
- 知识图可一键切换至 SQLite 后端降低内存

## 适用场景

- 让编码代理跨会话记住决策、错误与架构笔记
- 多代理（Claude/Gemini/Cursor）共享同一项目上下文
- 大型 Python 仓库中降低代理 token 消耗

## 场景标签

`知识图谱` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4: > Persistent memory and context for any AI tool. Not a chatbot — infrastructure.
> L24: It sits between your codebase and any AI tool, providing:
> L124:  locally. CogniRepo gives your AI agent (Claude Code, Cursor, Gemini CLI, ...) context; it does not call a model i

## 星数曲线

```mermaid
xychart-beta
    title "ashlesh-t/cognirepo 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-01"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-03 16 → 2027-01-01 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cb2fa8b14061` · [字段定义](../../DATASET.md)*
