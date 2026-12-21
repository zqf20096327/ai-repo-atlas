# Mcp-Brasil/mcp-brasil

⭐ 1,905 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Mcp-Brasil/mcp-brasil) · 组织维护

**将 AI agent 接入 70 个巴西公共 API 的 MCP 服务器**

基于 FastMCP 的 MCP 服务器，将 MCP 客户端（Claude、GPT、Copilot 等）连接到巴西政府与公共机构的 API 和数据源，覆盖经济、立法、透明度、司法、选举、环境、卫生、教育、公共安全、公共采购等领域。提供 69 个功能模块、521 个 tools、126 个 resources 与 97 个 prompts；大型数据集下载至本地 DuckDB 后以 SQL 查询；BM25 检索按问题只展示相关 tools；部分功能需免费 API key，4 个功能需 Anthropic key；自 0.15.0 起要求 Python 3.11+，4 个功能因数据源下线而停用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 521 个 tools 覆盖 69 个巴西公共数据源，含经济/立法/司法/选举/卫生等
- 大型数据集下载到本地 DuckDB 并以 SQL 应答（TSE、ANP、INEP、ANAC 等）
- BM25 检索按问题筛选展示相关 tools，支持多查询并行批处理
- 支持 stdio 与 HTTP 两种传输方式，4 个数据源因官方下线而停用

## 适用场景

- 让 Claude Desktop 等客户端用自然语言查询巴西政府支出与合同数据
- 分析 2014-2024 年选举候选人与竞选资金数据
- 查询央行 Selic/IPCA 等宏观经济时间序列并对比分析
- 查询司法诉讼、公共卫生机构与疫苗接种数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: O mcp-brasil liga agentes de IA (Claude, GPT, Copilot e outros clientes MCP) a APIs e bases do governo brasileiro: e
> L15: - Expõe 521 tools em 69 features. A lista completa está em Fontes de dados.
> L17: - `planejar_consulta` monta um plano que combina várias APIs, por exemplo gastos de um deputado com as votações e p

## 星数曲线

```mermaid
xychart-beta
    title "Mcp-Brasil/mcp-brasil 星数(近 20 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 1864 --> 1908
    line [1868, 1867, 1870, 1875, 1877, 1878, 1880, 1881, 1882, 1885, 1887, 1892, 1893, 1895, 1896, 1899, 1901, 1903, 1904, 1905]
```

2026-11-22 1,868 → 2026-12-21 1,905（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6bccf70dc76a` · [字段定义](../../DATASET.md)*
