# jgravelle/jcodemunch-mcp

⭐ 2,922 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**给 AI agent 按符号检索源码的本地 MCP 服务器，省 token**

基于 tree-sitter AST 解析的 MCP 服务器：对代码库建立一次本地索引，存符号元数据（签名、类型、限定名、字节偏移），agent 通过 search_symbols/get_symbol_source 等工具按函数、类、方法粒度取回源码而非整文件。默认仅暴露六工具前门，完整工具集分层开放；提供 get_call_hierarchy/get_blast_radius 等结构查询与预构建 starter pack。以 uv tool/uvx 安装，本地运行，免费个人使用，商用需购买许可。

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
- 结构查询：调用层级、变更影响面、类层级、死代码
- README 附可复现的 token 效率基准与 A/B 测试报告
- 一次 init 写入各客户端配置，支持 Claude Desktop .mcpb 包

## 适用场景

- 让 Claude Code/Cursor 等 agent 检索代码时不读整个文件
- 改动前查询 get_blast_radius 了解受影响的文件与符号
- 为常用框架预建索引省去首次扫描
- 会话内统计 token 节省量（get_session_stats）

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L30: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 
> L166: Using Cursor, Windsurf, Codex CLI, JetBrains AI Assistant, Junie, Antigravity, Gemini CLI, Qwen Code, Kiro, Cline,

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2867 --> 2924
    line [2872, 2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901, 2902, 2904, 2910, 2913, 2916, 2920, 2920]
```

2026-11-25 2,872 → 2026-12-24 2,920（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `267e25e10824` · [字段定义](../../DATASET.md)*
