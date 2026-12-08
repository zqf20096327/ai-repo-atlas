# KikeVen/zerikai_memory

⭐ 36 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/KikeVen/zerikai_memory) · 个人维护

**为 IDE 提供本地持久化、按工作区隔离的记忆的 MCP 服务器**

一个本地运行的 STDIO MCP 服务器，位于 IDE 与 LLM 之间：用 Tree-Sitter 解析代码库，将函数、类、docstring 等实体索引进本地 ChromaDB 向量库（.brain/ 目录），查询时按 L2 与 Lexical 重排检索并附带文件/行号来源引用，注入精简上下文片段而非原始大文件。面向使用支持 MCP 的 IDE 的开发者。带 Jev 云端与 Ollaya 本地两个可选证据评分层（默认关闭），按工作区路径生成 UUID 实现隔离与跨 IDE 共享。仅 Windows 由作者主动维护，macOS/Linux 仅验证可安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tree-Sitter 解析 + 本地 ChromaDB 向量索引，按工作区 UUID 隔离记忆
- MCP STDIO 接口，支持任意兼容 MCP 的 IDE（含 Claude Desktop 配置示例）
- 可选 Jev（云端 API）与 Ollaya（本地 GPU）证据评分层，默认关闭、fail-open
- .memignore 过滤与升级时保留已索引 .brain/ 数据的流程

## 适用场景

- 让 IDE 里的 AI agent 跨会话记住项目架构决策与约定
- 在 VS Code 与 Cursor 等多个 IDE 间共享同一份项目记忆
- 用精简索引片段替代整文件投喂以降低 token 消耗

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5:  Never lose your AI context again.
> L6: zerikai_memory provides persistent, workspace-isolated memory for every IDE that is local-first, cost-aware, and ins
> L64: Zerikai Memory runs as a **local STDIO MCP server** between your IDE and your LLM. It parses your codebase using tr

## 星数曲线

```mermaid
xychart-beta
    title "KikeVen/zerikai_memory 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-08 36 → 2026-12-08 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bf98085b92aa` · [字段定义](../../DATASET.md)*
