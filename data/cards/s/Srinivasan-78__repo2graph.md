# Srinivasan-78/repo2graph

⭐ 10 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Srinivasan-78/repo2graph) · [官网](https://srinidevops.com/repo2graph/) · 个人维护

**为 AI 编码代理构建代码库图谱，回答引用文件行号的代码问题**

repo2graph 用 tree-sitter 解析仓库生成调用/导入/共变图，再以 BM25 起步并沿图边扩展检索，返回带 [cite: path:start-end] 引用且受 token 上限约束的答案包；通过 CLI、stdio MCP 服务器（供 Claude Code、Cursor、VS Code 等）或 GitHub Action 使用。默认零依赖、本地运行、无 API key 与网络调用；可选 dense 路径需额外安装并下载模型。README 同时给出与 grep 的基准数据及自身限制（按名匹配调用、跨语言与动态派发不可见）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tree-sitter 单遍构建 CALLS/IMPORTS/CO_CHANGE 图，检索从 BM25 起步沿边扩展
- 每个答案块带文件与行号引用，MCP 路径上限 12,000 tokens
- 本地运行，默认无模型、无 API key、无网络调用
- 提供 MCP 服务器、CLI、GitHub Action 与 VS Code 扩展（预览版）

## 适用场景

- 让 Claude Code 或 Cursor 的编码代理回答关于代码库的问题并附出处
- 在 CI 中用 GitHub Action 对仓库做结构化代码检索
- 查询符号的调用者、被调用者、基类与共变文件
- 评估变更影响面（repo_blast_radius 反向闭包）

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L4:  Cited, token-bounded answers about a codebase, for coding agents and CI.
> L13: - **Where you already work:** the CLI, an MCP server for Claude Code and Cursor, or a GitHub Action.
> L15: - **Local:** no model, no API key, no network calls by default (details).

## 星数曲线

```mermaid
xychart-beta
    title "Srinivasan-78/repo2graph 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c5971e21b51c` · [字段定义](../../DATASET.md)*
