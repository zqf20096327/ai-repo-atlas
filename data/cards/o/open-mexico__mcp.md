# open-mexico/mcp

⭐ 19 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/open-mexico/mcp) · [官网](https://mcp.open-mexico.com) · 组织维护

**统一 MCP 服务器：让 AI 助手查询墨西哥公开数据**

用 Go 编写的 Model Context Protocol 服务器，作为查询墨西哥各公开开放数据门户的统一入口，可从 Claude、ChatGPT、Cursor、VS Code 等 LLM 客户端接入，支持远程 HTTP（https://mcp.open-mexico.com/mcp）或本地 stdio 两种传输方式。集成 28 个免密钥公共门户（CKAN、DKAN、GeoNode、ArcGIS 等 11 类平台适配器）及 4 个需可选 token 的官方 API（INEGI、Banco de México），提供最多 23 个只读西班牙语工具，输出 TOON/JSON/Markdown 格式，面向数据记者、经济学家、研究者与公民开发者。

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

- 单一 MCP 服务器统一接入最多 32 个墨西哥官方数据源与 23 个工具
- 支持 stdio 与 Streamable HTTP 双传输，提供 /llms.txt agent manifest
- 默认 TOON 紧凑表格格式以节省 LLM token，另支持 JSON 与 Markdown
- 内置 SSRF 防护、PII 清洗、间接提示注入防御等安全机制

## 适用场景

- 用自然语言向 AI 助手查询 INEGI 指标、汇率与通胀数据
- 跨联邦/州/市数据门户联合搜索并筛选数据集
- 查询企业注册（DENUE）或公路路线与过路费估算

## 场景标签

 · 领域:开放数据/政府数据基础设施

## 证据(README 行号)

> L52: **`mcp-mexico`** is an open-source, production-hardened **Model Context Protocol (MCP)** server written in **Go 1.2
> L54: Built with minimal dependencies on the official `github.com/modelcontextprotocol/go-sdk`, its active catalog integr
> L103: El objetivo central de **`mcp-mexico`** es permitir **consultar todos los datos abiertos publicados en México desd

## 星数曲线

```mermaid
xychart-beta
    title "open-mexico/mcp 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 8 --> 20
    line [9, 14, 15, 17, 18, 19, 19]
```

2026-12-23 9 → 2027-01-01 19（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b82bd2f29fde` · [字段定义](../../DATASET.md)*
