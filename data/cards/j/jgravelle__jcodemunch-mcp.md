# jgravelle/jcodemunch-mcp

⭐ 2,910 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**为 AI 编码代理提供符号级代码检索的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器，将代码库索引为函数、类、方法等符号元数据（签名、限定名、摘要、字节偏移），代理按符号取回精确代码而非整个文件，以减少上下文窗口消耗。提供 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius 等工具，索引与查询均在本地运行。通过 uv 安装，init 自动写入各客户端配置；个人使用免费，商业使用需购买许可。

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

- tree-sitter AST 解析，按符号而非文件取回代码
- 提供 get_blast_radius、find_importers 等结构性查询工具
- 本地索引，支持 Claude Desktop 扩展包与多家客户端
- starter packs 预建索引覆盖常用框架

## 适用场景

- 让编码代理只读取需要的函数，节省上下文窗口
- 查询修改某函数会影响哪些文件与符号
- 在不打开 IDE 的情况下检索跨仓库的代码结构

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L9: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compatib

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2851 --> 2915
    line [2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901, 2902, 2904, 2910]
```

2026-11-19 2,858 → 2026-12-18 2,910（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b469b31ec258` · [字段定义](../../DATASET.md)*
