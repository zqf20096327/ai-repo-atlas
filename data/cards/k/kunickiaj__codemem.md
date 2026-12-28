# kunickiaj/codemem

⭐ 87 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等编码 agent 提供跨会话持久记忆**

codemem 是面向 OpenCode、Claude Code、Codex、Pi 等编码 agent 的持久化记忆插件：自动捕获会话中的决策、死路与仓库特有陷阱，存入本地 SQLite，经 FTS5 BM25 词法检索与 sqlite-vec 语义检索合并重排后，自动注入后续提示。支持多 agent 共享同一项目级存储、P2P 跨机器同步、本地 Web 查看器与远程 MCP 访问。observer 处理调用用户配置的模型，可能产生费用；Linux 需设环境变量跳过 ONNX Runtime GPU 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动上下文注入：相关记忆无需手动搜索即可进入后续提示
- 混合检索：FTS5 BM25 词法 + sqlite-vec 语义，合并重排
- 本地优先存储于 SQLite，支持 P2P 同步与团队共享
- 通过 MCP 端点暴露 memory_session_search 等 15 个记忆工具

## 适用场景

- 新会话中让 agent 记得此前的技术决策及其原因
- 在多台机器或队友之间同步项目编码知识
- 为多个编码 agent 共享同一份项目记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and t
> L12: - **Local-first storage** — memories live in SQLite on your machine; observer processing uses your configured model
> L13: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-28"]
    y-axis "stars" 82 --> 89
    line [83, 84, 85, 86, 87, 88, 87, 87]
```

2026-11-29 83 → 2026-12-28 87（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `57d2457bb737` · [字段定义](../../DATASET.md)*
