# jgravelle/jcodemunch-mcp

⭐ 2,935 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**MCP 服务器：按符号检索代码，减少 agent 的 token 消耗**

jCodeMunch 是一个 MCP 服务器，用 tree-sitter 解析代码库并建立本地符号索引（签名、类型、字节偏移等），agent 通过 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius 等工具按符号精确取回代码而非整文件读取。本地运行、无需 API key 与账号。README 提供 token 消耗基准（tiktoken cl100k_base 计数）与 A/B 测试报告，支持 uv/uvx 安装及多客户端配置写入。非商业使用免费，商业需购买许可。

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

- tree-sitter AST 解析，本地符号索引，按符号取回源码
- get_blast_radius/find_importers 等结构化查询
- init 自动写入各客户端配置，支持 uv tool install/uvx
- 默认六工具前置门面，可查看实际暴露的工具集

## 适用场景

- 让 AI 编码助手只读取需要的函数而非整个文件
- 改动前查询某符号的调用层级与影响范围
- 为未克隆的框架用 starter pack 查询符号结构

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2868 --> 2941
    line [2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901, 2902, 2904, 2910, 2913, 2916, 2920, 2922, 2925, 2928, 2929, 2933, 2935]
```

2026-12-02 2,875 → 2026-12-31 2,935（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a337316a9697` · [字段定义](../../DATASET.md)*
