# Muvon/octofs

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Muvon/octofs) · [官网](https://octomind.run/product/octofs/) · 组织维护

**供 AI 编码代理调用的 Rust MCP 文件系统与代码探索服务器**

单个 Rust 二进制，通过 MCP 向 AI 助手提供两组工具：文件系统工具支持读取、精确文本替换、基于行 id 哈希的批量编辑（50 操作全有或全无）、shell 命令执行与 SSH/SFTP 远程文件访问；代码探索工具提供文件大纲、ast-grep 风格语法树搜索，以及查找定义、引用、调用者、被调用者、导入与类型层级的 symbol 工具。无索引命令、无数据库，首次查询时在内存中构建并按文件元数据刷新。查询有约 800 毫秒与 600 文件预算，超时返回部分答案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行 id（行号+双字母哈希）校验的批量编辑，行变更时编辑失败并返回现状
- symbol 工具支持 definition/references/callers/callees/path 等 9 种关系查询
- 无需索引与数据库，内存表随文件元数据每次调用刷新
- 通过 ssh:// URL 在远程主机上使用同一套文件工具

## 适用场景

- 让 AI 编码代理直接读写与搜索项目文件而不需人工粘贴
- 在编辑前用语法树搜索与调用图定位符号定义和引用
- 通过 SSH 让助手操作远程主机上的项目文件

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L3: Filesystem MCP server and code navigation for AI assistants: file outlines, ast-grep style search, find references a
> L12: *Standalone Rust binary that serves filesystem and code-exploration tools over the Model Context Protocol (MCP). Bu
> L20: Octofs is a single binary that gives an AI assistant two sets of tools over MCP. One set reads, searches, edits and

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octofs 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-30"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-12-01 23 → 2026-12-30 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5e3bc05e84d8` · [字段定义](../../DATASET.md)*
