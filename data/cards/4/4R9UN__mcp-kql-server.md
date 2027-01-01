# 4R9UN/mcp-kql-server

⭐ 24 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/4R9UN/mcp-kql-server) · 个人维护

**让 AI 客户端用自然语言执行 KQL 查询的 MCP 服务器**

一个 Model Context Protocol 服务器，将自然语言问题转换为 KQL 查询并在 Azure Data Explorer / Log Analytics 上执行，返回 JSON/CSV/表格结果与可视化报告。提供两个工具：execute_kql_query（自然语言转 KQL、直接执行、基于 schema 校验与修复）和 kql_schema_memory（schema 发现、缓存与 CAG 上下文排序）。通过 Azure CLI 认证，schema 缓存持久化到本地 SQLite，嵌入模型支持语义检索。支持 stdio/HTTP 等传输方式，可部署到 Azure Container Apps。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言转 KQL（NL2KQL）并直接执行，输出 JSON/CSV/表格格式
- schema 发现与缓存（SQLite 持久化）+ 基于 schema 的查询校验与修复
- Sentence Transformers 嵌入的语义检索与 CAG 上下文排序
- 支持 stdio/HTTP/SSE 传输与共享 HTTP 模式，可部署 Azure Container Apps

## 适用场景

- 在 Claude Desktop 或 VS Code 中用自然语言查询 Azure Data Explorer
- 数据分析师让 AI 生成并执行 KQL 分析与可视化
- 威胁狩猎场景下通过 AI 提示执行 KQL 查询（kql-threathunting 标签）
- DevOps 团队自动发现并缓存集群 schema 供 AI 引用

## 场景标签

`数据分析` `语义搜索` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L9: A Model Context Protocol (MCP) server that transforms natural language questions into optimized KQL queries with int
> L40: - **`execute_kql_query`**:
> L47: - **`kql_schema_memory`**:

## 星数曲线

```mermaid
xychart-beta
    title "4R9UN/mcp-kql-server 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-03 24 → 2027-01-01 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6f740745bbdd` · [字段定义](../../DATASET.md)*
