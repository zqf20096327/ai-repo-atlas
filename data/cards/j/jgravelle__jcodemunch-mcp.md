# jgravelle/jcodemunch-mcp

⭐ 2,897 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**面向 AI agent 的符号级代码检索 MCP 服务器，本地运行**

基于 tree-sitter AST 解析的 MCP 服务器：对代码库建立一次本地索引，存储函数/类/方法的签名、限定名、摘要与字节偏移等符号元数据，agent 通过 search_symbols、get_symbol_source、get_blast_radius、assemble_task_context 等工具按符号精确取回代码而非整个文件，并支持调用层级、导入者查询等结构化检索。默认仅暴露六个工具，其余在完整工具集中。经 uv 安装，init 自动写入各客户端配置；个人使用免费，商业使用需购买许可。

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

- tree-sitter 解析，按符号取回源码，含字节级精度定位
- get_blast_radius / find_importers / get_call_hierarchy 等结构化查询
- 自带 token 消耗基准与可复现脚本（benchmarks/REPRODUCING.md）
- init 自动写入 Claude Code/Cursor 等客户端配置，另有 Claude Desktop .mcpb 包

## 适用场景

- 让 coding agent 只取所需函数源码，减少上下文窗口占用
- 查询改动某符号会影响哪些文件与符号
- 为 Express/Fastify 等常用框架跳过首次索引，用 starter pack 直接使用

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L9: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compatib
> L28: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2795 --> 2906
    line [2804, 2836, 2841, 2842, 2843, 2850, 2852, 2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2897]
```

2026-11-06 2,804 → 2026-12-06 2,897（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1440949e2e31` · [字段定义](../../DATASET.md)*
