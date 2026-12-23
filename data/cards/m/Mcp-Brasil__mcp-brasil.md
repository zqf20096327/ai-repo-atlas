# Mcp-Brasil/mcp-brasil

⭐ 1,905 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Mcp-Brasil/mcp-brasil) · 组织维护

**把 AI Agent 接入 70 个巴西公共 API 的 MCP 服务器**

一个 MCP 服务器，将 Claude、GPT、Copilot 等 MCP 客户端连接到巴西政府与公共机构的 API 与数据集，覆盖经济、立法、透明度、司法、选举、环境、卫生、教育、公共安全、政府采购、航空与能源等领域，提供 522 个 tools、126 个 resources、97 个 prompts。大型数据集下载到本地 DuckDB 后用 SQL 查询；默认用 BM25 按问题筛选相关 tools；4 个 feature 需要 API key，15 个本地数据集按环境变量按需加载；Python 3.11+，stdio 或 HTTP 传输。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 522 个 tools 覆盖 69 个数据源 feature（经济/立法/司法/选举/环境等）
- 大型数据集下载至本地 DuckDB 后以 SQL 响应
- BM25 搜索按问题只向客户端展示相关 tools
- 提供 Claude Desktop/Code、VS Code、Cursor 等 MCP 客户端配置示例

## 适用场景

- 用自然语言查询巴西立法、政府采购与透明度数据
- 把 TSE 选举数据下载到本地 DuckDB 做离线分析
- 在 Claude Desktop 中查询央行 Selic/IPCA 时间序列
- 跨数据源对比各州卫生支出等公共数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: O mcp-brasil liga agentes de IA (Claude, GPT, Copilot e outros clientes MCP) a APIs e bases do governo brasileiro: e
> L15: - Expõe 522 tools em 69 features. A lista completa está em Fontes de dados.

## 星数曲线

```mermaid
xychart-beta
    title "Mcp-Brasil/mcp-brasil 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 1864 --> 1908
    line [1867, 1870, 1875, 1877, 1878, 1880, 1881, 1882, 1885, 1887, 1892, 1893, 1895, 1896, 1899, 1901, 1903, 1904, 1905, 1905]
```

2026-11-24 1,867 → 2026-12-23 1,905（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bef96dad7c58` · [字段定义](../../DATASET.md)*
