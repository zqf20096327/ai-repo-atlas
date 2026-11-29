# jgravelle/jcodemunch-mcp

⭐ 2,874 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**为 AI agent 提供符号级代码检索的本地 MCP 服务器**

以 MCP 服务器形式运行的本地代码检索工具：用 tree-sitter 解析代码库，建立符号级索引（签名、类型、限定名、字节偏移），agent 通过 search_symbols/get_symbol_source 等工具按需取回函数级实现而非整个文件，以降低 token 消耗。init 命令自动检测并写入各 MCP 客户端配置、安装保持索引新鲜的 hooks。面向使用 Claude Code、Cursor 等客户端的开发者。个人使用免费，商业使用需购买许可。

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

- 基于 tree-sitter AST 的符号级索引与按需源码取回
- 提供 get_blast_radius、find_importers 等结构化查询
- init 自动检测并配置多个 MCP 客户端与 hooks
- 默认仅暴露六个工具的门面模式，完整工具集分层开放

## 适用场景

- 让编码 agent 只取回所需函数，节省上下文窗口
- 跨仓库查询符号影响面与导入关系
- 为常用框架预装 starter pack 跳过首次索引

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L11: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compati

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 24 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 2797 --> 2881
    line [2808, 2811, 2815, 2818, 2822, 2827, 2829, 2804, 2836, 2841, 2842, 2843, 2850, 2852, 2857, 2858, 2859, 2858, 2856, 2859, 2872, 2871, 2874, 2874]
```

2026-10-27 2,808 → 2026-11-29 2,874（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dab5cefc515c` · [字段定义](../../DATASET.md)*
