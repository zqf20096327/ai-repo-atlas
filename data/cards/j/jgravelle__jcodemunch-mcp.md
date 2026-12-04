# jgravelle/jcodemunch-mcp

⭐ 2,889 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**为 AI agent 提供符号级代码检索的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器：对代码库建立本地符号索引（签名、类型、限定名、摘要、字节偏移），agent 通过 search_symbols/get_symbol_source 按符号获取精确源码而非整文件读取。默认暴露六个工具的前门接口，完整工具集可展开；init 命令自动检测并写入各 MCP 客户端配置，安装保持索引新鲜的 hooks。README 给出基于 tiktoken 的 token 消耗基准与复现文档。个人使用免费，商业使用需购买许可。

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

- tree-sitter 解析、按符号检索源码（search_symbols/get_symbol_source）
- 本地索引，本地优先运行
- init 自动检测并配置 Claude Code、Cursor、Codex、Cline 等 MCP 客户端
- 提供 find_importers、get_blast_radius 等结构化查询与基准复现文档

## 适用场景

- 让编码 agent 只取所需函数源码以节省上下文窗口
- 在多个已索引仓库间查询符号影响面（如改动波及范围）
- 为团队统一配置各 AI 编码客户端的代码检索工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L11: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compati
> L32: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2796 --> 2897
    line [2827, 2829, 2804, 2836, 2841, 2842, 2843, 2850, 2852, 2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889]
```

2026-11-01 2,827 → 2026-12-04 2,889（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `4d7cda79ed74` · [字段定义](../../DATASET.md)*
