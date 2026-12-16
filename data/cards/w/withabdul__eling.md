# withabdul/eling

⭐ 72 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/withabdul/eling) · 个人维护

**为 AI 编码代理提供本地优先长期记忆的 Rust 引擎**

以单个 SQLite 后端二进制形式分发的 Rust 记忆引擎，面向 Antigravity、Codex CLI、Cursor、OpenCode 及任意 MCP 客户端。写入路径不调用 LLM：每轮对话与工具结果带时间戳与哈希逐字存入本地 SQLite（WAL+FTS5+向量+图）。检索融合 BM25 全文、本地嵌入与实体图遍历（RRF、SQE、grep 兜底）；空闲期后台任务整理记忆；支持指令式永久擦除。提供 CLI、MCP server 与 AGENTS.md 规则块，跨代理共享记忆并按项目隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入路径零 LLM 调用，逐字存入单个本地 SQLite（WAL+FTS5+向量+图）
- 三路检索融合：FTS5 BM25 + 本地嵌入 + 实体图遍历（RRF/SQE/grep 兜底）
- One-Shot Sleep 后台整理：日期锚定、聚类去重、衰减与嵌入回填
- 指令式永久擦除：同步清理原始事件、索引、向量、图与规则文件

## 适用场景

- 给 Codex CLI/Cursor 等编码代理挂长期记忆，跨工具共享上下文
- 在离线或无 API key 环境下用 FTS-only 模式做记忆检索
- 团队按项目空间共享经审核的项目知识，隔离个人笔记
- 需要彻底删除某条敏感记忆并修复派生条目时使用 forget 命令

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **Local-first, high-recall long-term memory engine for AI coding agents (Antigravity, Codex CLI, Cursor, OpenCode
> L28: 3. **Recall from 3 complementary paths:** Full-text BM25 (`FTS5`), local dense embeddings (`EmbeddingGemma 2` via O
> L98: |**Coding Agent Integration**|Multi-harness MCP server + CLI + hooks (Antigravity, Codex, Cursor, OpenCode) + `AGEN

## 星数曲线

```mermaid
xychart-beta
    title "withabdul/eling 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 67 --> 72
    line [68, 69, 70, 71, 71]
```

2026-12-10 68 → 2026-12-16 71（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ae9f2044257b` · [字段定义](../../DATASET.md)*
