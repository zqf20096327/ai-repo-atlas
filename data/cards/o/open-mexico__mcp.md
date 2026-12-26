# open-mexico/mcp

⭐ 15 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/open-mexico/mcp) · [官网](https://mcp.open-mexico.com) · 组织维护

**统一 MCP 服务器：让 AI 助手直接查询墨西哥开放数据**

用 Go 编写的 Model Context Protocol 服务器，将 27 个经核验的墨西哥公共开放数据源（datos.gob.mx、Data México、IMSS、CDMX、各州门户等，含 16 个 CKAN v3、3 个 DKAN、3 个 GeoNode 等）聚合为单一接入点。提供联邦并行搜索、机构发现、数据集解析、表格过滤/投影/去重、列统计画像和受限资源预览，支持 DataStore/CSV/TSV/JSON/GeoJSON/XLSX/ZIP 并自动转码编码。通过 stdio 或无状态 Streamable HTTP 双传输接入 Claude、ChatGPT、Cursor、VS Code，无需注册和 API key，默认输出省 token 的 TOON 格式。面向数据记者、研究者、学生和公民开发者。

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

- 单一 MCP 端点联邦查询 27 个墨西哥开放数据源，无需 API key
- 7 个 MCP 工具：列门户/搜数据集/查机构/取数据集/预览/查询/画像
- 支持 stdio 与 Streamable HTTP 双传输及 MCP 多版本协议
- TOON/JSON/Markdown 三种输出格式，默认 TOON 节省 token

## 适用场景

- 用自然语言在 Claude 里搜索并汇总墨西哥政府开放数据
- 对话中过滤、排序表格数据并输出统计画像
- 接入自有 AI agent 统一查询分散的公共门户

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L50: **`mcp-mexico`** is an open-source, production-hardened **Model Context Protocol (MCP)** server written in **Go 1.2
> L69: |**Transportes**|`stdio` (local por defecto) y Streamable HTTP stateless (`/mcp`, `/healthz`, `/readyz`)|
> L103: - 🔌 **Transporte dual y MCP `2026-07-28`:** funciona en modo **`stdio`** local (separación estricta `stdout`/`stde

## 星数曲线

```mermaid
xychart-beta
    title "open-mexico/mcp 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 16
    line [9, 14, 15, 15]
```

2026-12-23 9 → 2026-12-26 15（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `141c5e563358` · [字段定义](../../DATASET.md)*
