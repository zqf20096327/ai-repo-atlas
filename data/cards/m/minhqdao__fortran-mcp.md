# minhqdao/fortran-mcp

⭐ 13 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/minhqdao/fortran-mcp) · 个人维护

**为 AI 辅助 Fortran 开发提供带引文文档检索的本地 MCP 服务器**

以 MCP 服务器形式向 AI 编码客户端提供策展的 Fortran 文档检索：支持词法搜索、语义搜索与混合搜索三种模式，返回带来源归属、版本信息与原文链接的片段。数据包在首次运行时自动安装，也可通过 data install 预装 core 或 semantic 包。提供 stdio 与 HTTP 两种服务方式，并给出 Claude Code、Codex、OpenCode 三类客户端的注册命令；文档来源逐条固定到特定修订版并附许可信息。需要 Python 3.11+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 词法/语义/混合三种搜索模式，返回带来源归属与版本信息的片段
- 26 个固定修订版的 Fortran 文档来源（fpm、gfortran、Flang、CMake、OpenMP 等）
- stdio 与 HTTP 两种服务器模式，配套 source sync 重建索引
- 提供 Claude Code、Codex、OpenCode 三类客户端接入命令

## 适用场景

- 让 AI 编码助手回答 Fortran 语言特性与编译器行为问题时附带文档出处
- 本地搭建 Fortran 文档检索服务供 MCP 客户端调用
- 按编译器或 Fortran 版本过滤文档检索结果

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11: Use Fortran MCP to improve AI-assisted Fortran development with cited documentation on language features, compiler 
> L13: It supports lexical search (matching words), semantic search (matching meaning), and hybrid search (combining both)
> L121: |`fortran-mcp`|Start the stdio MCP server.|

## 星数曲线

```mermaid
xychart-beta
    title "minhqdao/fortran-mcp 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d853a7134e4b` · [字段定义](../../DATASET.md)*
