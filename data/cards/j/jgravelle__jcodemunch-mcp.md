# jgravelle/jcodemunch-mcp

⭐ 2,910 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**面向 AI agent 的符号级代码检索 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器：一次性索引代码库，存储符号元数据（签名、种类、限定名、摘要、字节偏移）与原始文件内容，agent 按符号检索函数、类、方法与作用域化的上下文包，而非读取整个文件。提供 search_symbols、get_symbol_source、get_call_hierarchy、get_blast_radius 等工具，附 token 消耗基准测试与复现脚本。通过 uv/uvx/pipx/pip 及 Claude Desktop bundle 安装，支持任意 MCP 客户端。个人使用免费，商业用途需购买许可。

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

- tree-sitter AST 解析的符号级索引与字节级精确取回
- 提供 get_blast_radius、find_importers 等结构化查询工具
- 附可复现的 token 效率基准（benchmarks/REPRODUCING.md）
- init 命令自动写入各客户端配置，默认六工具前门+分层工具集

## 适用场景

- 让 AI agent 按符号取代码，减少上下文窗口消耗
- 改动前查询影响面（blast radius）与调用层级
- 跨多个已索引仓库探索代码结构

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L9: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compatib

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2852 --> 2908
    line [2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901, 2902, 2904]
```

2026-11-18 2,857 → 2026-12-17 2,904（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `63432cd3a0d5` · [字段定义](../../DATASET.md)*
