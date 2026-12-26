# urbanmorph/geodata

⭐ 48 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/urbanmorph/geodata) · [官网](https://bharatlas.com) · 个人维护

**印度开放地理数据目录：浏览下载图层并提供 MCP 服务器**

bharatlas 将印度各级行政边界、水系、环境、基础设施、交通、健康、农业与财政等 200+ 开放地理图层集中在一个站点：每个图层可在 MapLibre 地图上查看、按字段筛选切片，并整体下载为 GeoParquet、PMTiles、GeoJSON 等格式。同一数据通过 REST API 与 stdio/hosted MCP 服务器（bharatlas-mcp，20 个工具）暴露给 LLM 助手，读取无需账号与 API key。社区可在 collect 采集点位并经审核后提交图层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 200+ 印度开放地理图层，含社区提交审核机制
- MCP 服务器提供 20 个工具，hosted 端点无需安装、无需密钥
- 图层整体下载为 GeoParquet/PMTiles/GeoJSON/KML/Shapefile
- 发布版本按 SHA-256 固定并配 w3id.org 持久标识

## 适用场景

- 在 AI 助手中用自然语言查询印度行政区划与地理图层
- 下载村庄/选区边界数据到 DuckDB、GeoPandas 或 QGIS 做分析
- 为 Web 地图获取 PMTiles 格式图层
- 通过 collect 表单从手机采集野外点位

## 场景标签

 · 领域:地理信息/开放数据

## 证据(README 行号)

> L29: bharatlas is an atlas of India's open geo layers, from the national boundary down to villages and city wards, with 
> L47: - **MCP server** (`bharatlas-mcp`): 20 tools for AI assistants, for reading layers, sending the user's feedback on 
> L84: `bharatlas-mcp` is a stdio MCP server published on npm and in the official MCP Registry as `io.github.sathya-sankar

## 星数曲线

```mermaid
xychart-beta
    title "urbanmorph/geodata 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 47, 48, 48]
```

2026-11-27 44 → 2026-12-26 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7aed5d85b9f3` · [字段定义](../../DATASET.md)*
