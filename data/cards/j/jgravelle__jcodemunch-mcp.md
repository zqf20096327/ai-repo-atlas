# jgravelle/jcodemunch-mcp

⭐ 2,877 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**供 AI agent 按符号级检索代码的本地 MCP 服务器**

jCodeMunch MCP 是一个本地运行的 MCP 服务器：用 tree-sitter 解析代码库 AST，建立包含符号签名、种类、限定名、摘要与字节偏移的本地索引，agent 通过 search_symbols/get_symbol_source 按符号取回精确实现而非整文件读取。默认仅暴露 6 个工具的入口集，完整工具集分层开放；init 命令自动检测并写入多种 MCP 客户端配置、安装保持索引新鲜的 hooks。README 给出基于 tiktoken 计数的 token 效率基准与 A/B 测试数据。个人使用免费，商业使用需购买许可。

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

- tree-sitter AST 解析建立本地符号索引，按符号取回精确实现
- init 自动检测 Claude Code、Cursor、Windsurf、Codex 等客户端并写入配置
- 默认六工具入口集，jcodemunch-mcp surface 查看实际暴露的工具
- 提供可复现的 token 效率基准（benchmarks/REPRODUCING.md）

## 适用场景

- 让 coding agent 只取需要的函数源码而不读整个文件
- 减少 agent 会话中因整文件读取产生的 token 消耗
- 用 get_blast_radius/find_importers 等结构性查询分析代码影响面

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L11: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compati
> L32: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 23 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 2797 --> 2884
    line [2815, 2818, 2822, 2827, 2829, 2804, 2836, 2841, 2842, 2843, 2850, 2852, 2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2877]
```

2026-10-29 2,815 → 2026-12-01 2,877（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a665376acf62` · [字段定义](../../DATASET.md)*
