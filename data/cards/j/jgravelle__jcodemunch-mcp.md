# jgravelle/jcodemunch-mcp

⭐ 2,897 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**给 AI agent 用的符号级代码检索 MCP 服务器，省 token**

基于 tree-sitter AST 解析的 MCP 服务器，将代码库索引进本地结构化符号索引（签名、限定名、字节偏移等），agent 通过 search_symbols/get_symbol_source 按函数、类等符号粒度取回代码而非整文件读取。提供 get_blast_radius、find_importers 等结构化查询，默认暴露六工具前门，其余工具分层开启；init 命令自动检测并写入各 MCP 客户端配置与保持索引新鲜的 hooks。免费供个人使用，商业用途需购买许可。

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

- tree-sitter 解析、本地索引，按符号精确取回源码
- 自带可复现 token 基准（对 grep-and-read 平均省 96.3%）
- init 自动配置 Claude Code/Cursor/Windsurf/Codex 等 MCP 客户端并装 hooks
- 默认六工具前门 + adaptive_tiering 分层工具集

## 适用场景

- 让 Claude Code/Cursor 等 agent 检索大仓库时少读整文件
- 评估改动影响面（get_blast_radius）与死代码
- 多仓库间做结构化查询（谁引用了这个函数）

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L11: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compati

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2795 --> 2906
    line [2829, 2804, 2836, 2841, 2842, 2843, 2850, 2852, 2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897]
```

2026-11-02 2,829 → 2026-12-05 2,897（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `45514b510f72` · [字段定义](../../DATASET.md)*
