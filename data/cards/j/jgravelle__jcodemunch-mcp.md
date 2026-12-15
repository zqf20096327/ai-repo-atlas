# jgravelle/jcodemunch-mcp

⭐ 2,901 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**给 AI 编码 agent 提供符号级代码检索的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器，将代码库索引一次后按符号（函数/类/方法）而非整个文件检索，提供 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius 等工具，以减少 agent 上下文窗口中的 token 消耗。README 给出基于 tiktoken 的可复现基准与 A/B 测试报告。个人使用免费，商业使用需购买许可；支持 uv tool/uvx/pipx/Claude Desktop bundle 等多种安装方式，本地运行。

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

- 按符号检索源码并附带字节级精确偏移，本地索引与本地运行
- 提供 get_call_hierarchy、get_blast_radius 等结构化查询工具
- README 附可复现基准与 50 次 A/B 测试的方法学文档
- 支持 Claude Code、Cursor、VS Code 等 MCP 兼容客户端，init 自动写入配置

## 适用场景

- 让编码 agent 按符号取代码而非整读文件
- 查询函数调用层级与变更影响范围
- 在本地索引多个仓库后供 agent 精确取源码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L9: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compatib

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 2848 --> 2905
    line [2852, 2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901, 2901]
```

2026-11-16 2,852 → 2026-12-15 2,901（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `edf262db4b7a` · [字段定义](../../DATASET.md)*
