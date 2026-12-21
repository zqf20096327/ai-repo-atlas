# jgravelle/jcodemunch-mcp

⭐ 2,916 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**为 AI 编程代理提供符号级代码检索的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器，将代码库索引一次后按符号（函数/类/方法）精确返回源码片段，而非整个文件，以节省代理的上下文窗口。提供 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius 等工具，默认仅暴露六个工具，完整工具集在门面之后。本地索引存储于 ~/.code-index，通过 uv tool install 或 Claude Desktop bundle 安装。个人使用免费，商业使用需购买许可证。README 声称基准测试中每次查找平均减少 96.3% token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tree-sitter AST 解析，按符号返回精确源码而非整文件
- get_blast_radius/get_call_hierarchy 等结构性查询
- 默认六工具门面设计，完整工具集分层暴露
- 预置 starter pack 跳过常见框架的初次索引

## 适用场景

- 让 Claude Code/Cursor 等代理只读取所需函数，节省上下文窗口
- 修改前评估改动影响的文件与符号范围
- 查询谁调用了某函数、死代码等结构性问题

## 场景标签

`编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L30: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 
> L166: Using Cursor, Windsurf, Codex CLI, JetBrains AI Assistant, Junie, Antigravity, Gemini CLI, Qwen Code, Kiro, Cline,

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2850 --> 2922
    line [2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901, 2902, 2904, 2910, 2913, 2916, 2916]
```

2026-11-22 2,856 → 2026-12-21 2,916（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `28a6d0c6a658` · [字段定义](../../DATASET.md)*
