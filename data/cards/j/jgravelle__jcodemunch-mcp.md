# jgravelle/jcodemunch-mcp

⭐ 2,900 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**给 AI agent 按符号检索代码的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器，将代码库索引为符号级元数据（签名、类型、限定名、字节偏移），agent 通过 search_symbols/get_symbol_source 等工具按需取回单个函数或类的实现，而非整个文件，以减少上下文窗口消耗。新安装默认暴露六个工具，完整工具集分层开放；支持 Claude Code、Cursor、VS Code 等 MCP 客户端，init 自动写入各客户端配置。免费供个人使用，商业用途需购买许可。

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

- 按符号检索：返回单个函数/类的源码与字节级精确上下文
- 结构化查询工具：get_call_hierarchy、get_blast_radius、get_file_outline
- 本地索引一次，后续查询按符号取回，附 get_session_stats 统计 token 用量
- starter pack 预建索引，跳过常用框架的初始索引

## 适用场景

- 让 agent 在大型代码库中定位并读取特定函数实现
- 评估修改某函数会波及哪些文件与符号
- 为团队共享一份 .mcp.json 统一 agent 的代码检索工具

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L28: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 
> L9: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compatib

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2838 --> 2906
    line [2843, 2850, 2852, 2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2900]
```

2026-11-12 2,843 → 2026-12-11 2,900（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `38485aaad948` · [字段定义](../../DATASET.md)*
