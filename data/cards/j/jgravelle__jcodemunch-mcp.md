# jgravelle/jcodemunch-mcp

⭐ 2,898 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**为 AI agent 提供符号级代码检索的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器，对代码库建立本地索引后，让 agent 按符号（函数、类、方法、常量）精确取回源码，而非读取整个文件。提供 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius、assemble_task_context 等工具，默认暴露六工具入口，完整工具集分层开启。通过 uv 安装，init 自动写入各客户端配置，附带 token 节省基准测试与复现脚本。免费供个人使用，商业用途需购买许可。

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

- tree-sitter AST 索引，按符号字节级精确取回源码
- 提供 get_blast_radius、find_importers 等结构性查询
- 默认六工具入口，支持工具分层与 per-repo 配置覆盖
- 支持 Claude Code、Cursor、VS Code 等 MCP 客户端，init 自动写配置

## 适用场景

- 让编码 agent 只取所需函数源码以节省上下文窗口
- 跨索引仓库查询改动影响范围（blast radius）
- 查看调用层级、类层次与死代码等结构性问题
- 在无法运行 IDE 的环境中做符号检索

## 场景标签

 · 领域:开发者工具/AI 编码

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L28: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 2795 --> 2907
    line [2804, 2836, 2841, 2842, 2843, 2850, 2852, 2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898]
```

2026-11-07 2,804 → 2026-12-07 2,898（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2e67d78e32a4` · [字段定义](../../DATASET.md)*
