# jgravelle/jcodemunch-mcp

⭐ 2,913 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**为 AI agent 提供符号级代码检索的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器，对代码库建立一次本地索引后，让 agent 按函数、类、方法等符号精确获取源码片段而非整文件读取。提供 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius 等工具，默认安装只暴露六个工具门面。通过 uv 安装运行，`init` 自动写入各客户端配置；README 给出基于 tiktoken 的 token 节省基准测试及复现脚本。许可为个人使用免费、商业使用需购买商业许可。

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

- 基于 tree-sitter 的符号级索引与按需精确取源（字节级偏移）
- get_blast_radius / find_importers 等结构化查询，无需 IDE 运行
- 默认六工具门面，`surface` 命令可查看实际暴露的工具集
- 提供预构建 starter packs 跳过常用框架的首次索引

## 适用场景

- 让 coding agent 按符号取代码，减少上下文窗口占用
- 改动前评估影响面：哪些文件和符号会受影响
- 在多个已索引仓库间查询调用层级与死代码

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L28: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 
> L164: Using Cursor, Windsurf, Codex CLI, JetBrains AI Assistant, Junie, Antigravity, Gemini CLI, Qwen Code, Kiro, Cline,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d19f53f1e29f` · [字段定义](../../DATASET.md)*
