# Muvon/octofs

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Muvon/octofs) · [官网](https://octomind.run/product/octofs/) · 个人维护

**面向 AI 编码助手的 MCP 文件系统与代码探索服务器**

单个 Rust 二进制，通过 MCP 协议向 AI 助手提供两类工具：文件读写、批量编辑、shell 命令执行、SSH/SFTP 远程访问；以及代码探索——文件大纲、ast-grep 风格语法树搜索、symbol 关系查询（定义/引用/调用者/被调用者/导入/类型层级）。不建索引库，首次查询时在内存建表并按文件元数据刷新，单次查询有 800ms/600 文件上限，图关系查询仅限本地且基于名称匹配，标注 (guess)。STDIO 与 HTTP 两种传输，HTTP 非回环绑定需 bearer token。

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

- batch_edit 使用 N:hh 行 id（位置+内容哈希），过期 id 编辑失败并返回当前位置
- 无索引数据库：内存表按文件元数据即时刷新
- symbol 工具支持 9 种关系查询，覆盖 17 种语言（特性不一）
- 支持 SSH/SFTP 远程文件操作与远程大纲/定义/引用查询

## 适用场景

- 让 AI 编码助手直接读写和搜索项目文件而无需粘贴代码
- AI 查询符号定义、引用与调用关系后直接精准编辑
- 通过 ssh:// 路径操作远程主机上的项目文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: *Standalone Rust binary that serves filesystem and code-exploration tools over the Model Context Protocol (MCP). Bu
> L20: Octofs is a single binary that gives an AI assistant two things over MCP: tools to read, search, edit and copy file
> L3: Filesystem MCP server and code navigation for AI assistants: file outlines, ast-grep style search, find references a

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octofs 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-21"]
    y-axis "stars" 19 --> 26
    line [20, 21, 23, 24, 25, 25]
```

2026-11-22 20 → 2026-12-21 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3c8ff45ba401` · [字段定义](../../DATASET.md)*
