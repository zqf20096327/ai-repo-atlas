# ashishsinha1602/schemagate

⭐ 130 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ashishsinha1602/schemagate) · [官网](https://ashishsinha1602.github.io/schemagate/) · 个人维护

**给 Text-to-SQL 做按权限裁剪 schema 的库：模型只看到可读表**

面向把 LLM 接到数据库上的开发者：在选择阶段先按调用者的 grants 过滤表目录，被禁表直接不进入 prompt，而非靠 RLS 事后拦行；同时压缩 schema token（自报 50+ 表库中位减少 91.1%）。选择器默认离线（BM25+哈希嵌入器），可选接入自有模型加表；随 pip 包附 MCP server、多数据库驱动与本地编译组件。支持 Postgres/Oracle/MySQL/SQL Server/SQLite，集成 LangChain、LlamaIndex、MCP 等。附 hosted 版 schemagate.app（7 天试用）与付费 pilot 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按调用者身份过滤 schema，受限表不进入 prompt
- 默认离线选择器（BM25+哈希嵌入器），无需 API key
- 附带 MCP server、studio 页面与浏览器演示（1,789 用例与 Python 版对齐）
- 一条 pip 命令包含 MCP server 与四大数据库驱动

## 适用场景

- 给企业数据仓库上的 SQL agent 加按角色的表级权限控制
- 大库上压缩 text-to-SQL 的 prompt token 成本
- 在 VS Code/Claude Code 里通过 MCP 对数据库做受限自然语言问答

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L20: Most text-to-SQL prompts carry the whole schema, and on a big database that is most of the prompt, on every questio
> L214: tables everywhere: Python, the CLI, MCP, Studio, LangChain, LangGraph, LlamaIndex and Pydantic AI. OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "ashishsinha1602/schemagate 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-31"]
    y-axis "stars" 126 --> 141
    line [127, 128, 129, 140, 139, 140, 131, 130, 130]
```

2026-12-02 127 → 2026-12-31 130（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `4165b09c662a` · [字段定义](../../DATASET.md)*
