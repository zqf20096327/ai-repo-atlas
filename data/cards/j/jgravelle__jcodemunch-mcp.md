# jgravelle/jcodemunch-mcp

⭐ 2,916 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**为 AI agent 提供符号级代码检索的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器：对代码库建立一次本地索引，存储符号元数据（签名、类型、限定名、字节偏移），agent 通过 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius 等工具按符号取回精确代码而非整文件，以降低上下文窗口消耗。本地运行，支持 Claude Code、Cursor、VS Code 等 MCP 客户端，init 可写入各客户端配置。个人使用免费，商业使用需购买许可。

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

- tree-sitter AST 解析，按符号精确取回函数/类源码
- get_blast_radius 跨索引仓库报告变更影响范围
- init 自动写入各 MCP 客户端配置，本地索引无需联网
- starter packs 预建常见框架索引，跳过首次索引

## 适用场景

- 让 coding agent 只取所需函数源码而非整个文件
- 在改动前查询某符号的调用层级与影响范围
- 多仓库间通过结构化查询定位代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L9: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compatib
> L30: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2851 --> 2918
    line [2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901, 2902, 2904, 2910, 2913]
```

2026-11-20 2,859 → 2026-12-19 2,913（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `01bb9fac73b3` · [字段定义](../../DATASET.md)*
