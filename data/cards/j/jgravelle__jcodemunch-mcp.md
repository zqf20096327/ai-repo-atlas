# jgravelle/jcodemunch-mcp

⭐ 2,900 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**为 AI agent 提供符号级代码检索的 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器，将代码库索引一次后按符号（函数、类、方法）而非整个文件检索源码，提供 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius 等工具。索引与元数据存储在本地。通过 uv tool install 安装，init 自动写入各客户端配置；支持 Claude Desktop bundle、pipx 等安装方式。README 自述基准测试显示相比 grep-and-read 平均减少 96.3% token。免费用于个人用途，商业用途需购买许可。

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

- 基于 tree-sitter AST 的符号级代码检索，本地索引运行
- 提供 get_blast_radius、get_call_hierarchy 等结构化查询工具
- 提供 starter pack 预建索引（jcodemunch-mcp install-pack）
- init 命令自动写入各客户端配置

## 适用场景

- 让 coding agent 只取所需函数源码而不是整个文件
- 分析修改某函数会影响哪些文件和符号
- 在多个已索引仓库间查询代码结构

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L28: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 
> L9: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compatib

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 21 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 2845 --> 2906
    line [2850, 2852, 2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900]
```

2026-11-14 2,850 → 2026-12-13 2,900（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6405eff2c224` · [字段定义](../../DATASET.md)*
