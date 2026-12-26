# jgravelle/jcodemunch-mcp

⭐ 2,925 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/jgravelle/jcodemunch-mcp) · [官网](https://jcodemunch.com/) · 个人维护

**供 AI 编码代理按符号检索代码的本地 MCP 服务器**

基于 tree-sitter AST 解析的 MCP 服务器，对代码库一次性建立索引，存储符号元数据（签名、类型、限定名、字节偏移），代理通过 search_symbols、get_symbol_source、get_blast_radius 等工具按函数/类粒度取回代码而非整文件读取，以降低上下文窗口消耗。本地运行，无需 API key。README 给出 15 次检索的 token 对比基准与 A/B 测试报告。个人使用免费，商业使用需购买许可。通过 uv/uvx/pipx/pip 安装，支持 Claude Desktop bundle。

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

- tree-sitter AST 解析，按符号而非文件检索代码
- get_blast_radius/find_importers 等结构化查询
- 本地索引与本地运行，无需 API key 和账户
- 提供 15 次检索基准的可复现方法与数据

## 适用场景

- 让编码代理只取需要的函数源码而不读整个文件
- 修改前查看改动会影响哪些文件与符号
- 查询未克隆的框架符号（starter packs）

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L3: **An MCP server that retrieves source code by symbol, not by file, using tree-sitter AST parsing.** It uses 96.3% fe
> L30: **jCodeMunch indexes a codebase once and lets agents retrieve only the exact code they need**: functions, classes, 
> L9: Works with **Claude Code**, **Cursor**, **VS Code**, **Codex CLI**, **Windsurf**, **Continue**, and any MCP-compatib

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jcodemunch-mcp 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2866 --> 2930
    line [2871, 2874, 2877, 2875, 2874, 2889, 2897, 2898, 2901, 2900, 2899, 2900, 2901, 2902, 2904, 2910, 2913, 2916, 2920, 2922, 2925]
```

2026-11-27 2,871 → 2026-12-26 2,925（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4e7261cd2839` · [字段定义](../../DATASET.md)*
