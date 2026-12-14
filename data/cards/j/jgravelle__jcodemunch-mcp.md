# jgravelle/jcodemunch-mcp

⭐ 2,901 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**为 AI 编码代理提供符号级代码检索的 MCP 服务器**

基于 tree-sitter AST 解析的本地 MCP 服务器，将代码库索引为符号级元数据（签名、类型、限定名、字节偏移），让代理按符号检索函数/类的精确实现而非整读文件，以减少上下文窗口的 token 消耗。提供 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius 等工具，支持 Claude Code、Cursor、Codex CLI 等任何 MCP 客户端。通过 uv tool install 安装，init 自动写入各客户端配置。个人使用免费，商业用途需购买许可。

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

- tree-sitter AST 解析构建本地符号索引，按符号精确检索代码
- 官方 15 次查询基准显示平均每次查询较 grep-and-read 减少 96.3% token
- 提供 get_call_hierarchy、get_blast_radius 等结构化代码查询工具
- 支持 Claude Desktop 扩展包与 VS Code、Cursor 一键安装

## 适用场景

- 让 AI 编码代理只检索所需函数而非整读文件，节省上下文窗口
- 分析修改某函数会影响哪些文件与符号（blast radius）
- 查询函数调用层级、类继承结构与死代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L28: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 
> L78: uv tool install jcodemunch-mcp

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2845 --> 2906
    line [2850, 2852, 2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901]
```

2026-11-15 2,850 → 2026-12-14 2,901（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `6bda4228e5ec` · [字段定义](../../DATASET.md)*
