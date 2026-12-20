# Mcp-Brasil/mcp-brasil

⭐ 1,904 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Mcp-Brasil/mcp-brasil) · 组织维护

**把 AI agent 接入 69 个巴西公共数据源的 MCP 服务器**

基于 FastMCP 的 MCP 服务器，将 Claude、GPT、Copilot 等 AI 客户端接入巴西政府与公共数据：覆盖经济、立法、透明度、司法、选举、环境、卫生、教育、公共安全等 15 个领域，共 524 个 tools、126 个 resources、97 个 prompts。65 个 API 无需密钥，4 个需免费注册密钥；支持 DuckDB 本地缓存大数据集（opt-in 环境变量）、跨源交叉引用规划、批量并行查询与 BM25 工具过滤。独立项目，非巴西政府官方服务；MIT 仅覆盖代码，各数据源另有许可。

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

- 524 tools 覆盖 15 个主题领域的巴西公共数据 API
- 65 个 API 无需密钥，4 个使用免费注册密钥
- DuckDB 本地缓存大数据集（TSE、INEP、ANP 等，opt-in）
- BM25 搜索过滤 524 个 tools 并支持批量并行执行

## 适用场景

- 用自然语言查询巴西立法、选举与政府支出数据
- 交叉对比多个官方数据源（如 TCE-SP 与 IBGE）
- 在本地 SQL 分析大型公开数据集（候选人、学校、航班）

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: Conecte AI agents (Claude, GPT, Copilot, etc.) a dados governamentais do Brasil — economia, legislação, transparênc
> L21: - **524 tools** em 69 features cobrindo 15 áreas — economia, legislativo, transparência, judiciário, eleitoral, amb
> L36: pip install mcp-brasil

## 星数曲线

```mermaid
xychart-beta
    title "Mcp-Brasil/mcp-brasil 星数(近 20 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1864 --> 1907
    line [1868, 1867, 1870, 1875, 1877, 1878, 1880, 1881, 1882, 1885, 1887, 1892, 1893, 1895, 1896, 1899, 1901, 1903, 1904, 1904]
```

2026-11-21 1,868 → 2026-12-20 1,904（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9ccfcf8ce288` · [字段定义](../../DATASET.md)*
