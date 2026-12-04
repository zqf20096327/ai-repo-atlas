# jgravelle/jcodemunch-mcp

⭐ 2,889 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**给 AI 代理提供符号级代码检索的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器：对代码库建立一次本地索引，存储符号签名、类型、限定名、摘要与字节偏移等结构化元数据，代理按符号检索函数/类的精确实现而非整个文件，以减少上下文窗口消耗。默认暴露六个工具的前门接口，完整工具集在其后。`init` 命令自动检测 Claude Code、Cursor 等客户端并写入配置，安装保持索引新鲜的钩子。个人使用免费，商业使用需购买许可。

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

- tree-sitter AST 解析，按符号检索代码（签名/摘要/字节偏移）
- 本地索引，local-first 运行
- get_blast_radius / find_importers 等结构性查询
- init 自动检测并配置多个 MCP 客户端，含可选钩子

## 适用场景

- 让编码代理只取需要的函数源码而非整文件
- 查询改动某符号会影响哪些文件与符号
- 为常用框架预装 starter pack 跳过首次索引

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L32: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 
> L11: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compati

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d699fb7242fa` · [字段定义](../../DATASET.md)*
