# ingvar-soloma/microindex-mcp

⭐ 4 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/ingvar-soloma/microindex-mcp) · [官网](https://ingvarsoloma.dev/writing/ast-indexing-microindex) · 个人维护

**给 AI 编码助手的本地 AST+向量代码索引 MCP 服务器，降低 token 消耗**

本地运行的代码索引与 MCP 服务器：用 Tree-sitter 解析 Python/TS/JS/PHP/Vue 等代码生成结构化 chunk，经本地（默认 all-MiniLM-L6-v2）或云端嵌入后存入 LanceDB，通过 FastMCP 暴露 search_code 与 get_code_chunk 两个工具，并附带约束 agent 先查索引再做全文读取的 Governance 规则模板、post-commit 自动重建索引钩子与基准测试脚本。面向使用 Claude Code、Cursor 等 MCP 兼容 AI 编码助手的开发者，安装通过 make setup（uv/venv），Linux 默认安装 CPU 版 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2 工具 FastMCP stdio 服务器（search_code / get_code_chunk）减少工具 schema 开销
- Tree-sitter AST chunking + LanceDB 本地向量索引，支持增量索引与 post-commit 钩子自动重建
- 嵌入后端可选本地 all-MiniLM-L6-v2、Ollama、OpenAI 兼容接口或 Gemini，切换时自动检测并重建向量
- 提供 make bench 基准与从 git 历史自动生成查询套件的脚本

## 适用场景

- 让 Claude Code / Cursor 等编码助手先查索引再读代码，减少上下文 token 消耗
- 在本地为私有代码库建立不外发的语义+符号代码检索
- 为多仓库注册一个全局 MCP 服务器并按需传入项目目录

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Stop letting coding agents burn 10,000+ tokens grepping and reading entire files just to find one method. **MicroInd
> L123: Register a stdio MCP server pointing to the shared `microindex-mcp` `.venv` and set `INDEXER_DATA_DIR` to your pro
> L174: ### Supported AI Hosts (MCP Clients)

## 星数曲线

```mermaid
xychart-beta
    title "ingvar-soloma/microindex-mcp 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ccf38edbb55f` · [字段定义](../../DATASET.md)*
