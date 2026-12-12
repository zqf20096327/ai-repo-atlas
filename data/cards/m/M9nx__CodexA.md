# M9nx/CodexA

⭐ 35 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/M9nx/CodexA) · [官网](https://codex-a.dev) · 个人维护

**给 AI 编码助手与开发者提供本地代码库语义搜索与理解工具**

本地运行的语义代码智能 CLI：索引仓库、解析函数/类结构、生成嵌入并支持语义/关键词/混合/正则多模式搜索；内置 Rust 搜索引擎（HNSW、BM25、tree-sitter）。通过 CLI、HTTP bridge、MCP server 三种方式向 AI agent 暴露 13 个工具，可与 GitHub Copilot 等助手集成。语义索引需安装 ml extras（PyTorch 约 2 GB RAM，可选 ONNX 后端），LLM 命令需另行配置 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个工具经 CLI/HTTP/MCP 暴露给任意 AI agent 调用
- Rust 原生搜索引擎：HNSW 近邻检索、BM25、tree-sitter AST（10 种语言）
- 多模式搜索：语义、BM25、正则、RRF 混合、ripgrep 后备
- 4 阶段 RAG 流水线：检索→去重→重排→组装，带来源引用

## 适用场景

- 让 Copilot/Cursor 等 AI 助手在大代码库中做语义检索与影响分析
- 本地索引私有仓库并做跨仓库搜索与依赖分析
- 为 agent 框架提供 MCP 形式的代码理解工具集
- 用 TUI 在终端交互式探索代码结构

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: **CodexA** is a lightweight developer intelligence engine designed to cooperate
> L17: structured tool protocol that any AI agent can call over HTTP or CLI.
> L29: |**AI Agent Protocol**|13 built-in tools exposed via HTTP bridge, MCP server (13 tools with pagination/cursors), MC

## 星数曲线

```mermaid
xychart-beta
    title "M9nx/CodexA 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-13 35 → 2026-12-12 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `0c805f09ef48` · [字段定义](../../DATASET.md)*
