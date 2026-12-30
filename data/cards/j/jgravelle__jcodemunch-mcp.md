# jgravelle/jcodemunch-mcp

⭐ 2,933 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**为 AI agent 提供符号级代码检索的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器：对代码库建一次本地索引，存储符号签名、类型、限定名与字节偏移等元数据，agent 通过 search_symbols、get_symbol_source、get_blast_radius 等工具按符号获取精确代码片段而非整个文件。README 提供 token 节省基准（对照 grep-and-read）、生产 A/B 测试数据与多客户端配置方法；个人使用免费，商用需购买许可。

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

- tree-sitter AST 解析，按符号检索精确代码实现（字节级精度）
- get_blast_radius/find_importers 等结构化查询工具
- 本地索引运行，无需 API key 与账号
- 默认六工具入口，支持自适应工具分层

## 适用场景

- 让 coding agent 按函数/类检索代码而不读整个文件
- 评估改动某符号会影响哪些文件（blast radius）
- 在 context window 有限的 agent 会话中降低 token 消耗
- 为未克隆的框架安装预构建 starter pack 查询符号

## 场景标签

 · 领域:开发者工具/AI Coding

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L9: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compatib
> L30: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2869 --> 2938
    line [2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901, 2902, 2904, 2910, 2913, 2916, 2920, 2922, 2925, 2928, 2929, 2933]
```

2026-12-01 2,877 → 2026-12-30 2,933（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `237f4dea366a` · [字段定义](../../DATASET.md)*
