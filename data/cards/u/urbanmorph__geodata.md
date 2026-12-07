# urbanmorph/geodata

⭐ 44 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/urbanmorph/geodata) · [官网](https://bharatlas.com) · 组织维护

**印度开放地理数据目录：182 个图层可浏览、筛选、下载，附 MCP 服务器**

bharatlas 将印度开放地理图层（行政边界、市镇选区、水体、环境、基础设施、交通、卫生、财政等 182 层）集中于一处：网页端在 MapLibre 地图上查看、按 schema 切片筛选，并可整层下载为 GeoParquet、PMTiles、GeoJSON、KML、Shapefile；同一数据通过 REST API 与 19 个工具的 stdio MCP 服务器暴露给 LLM。社区可在开放许可下提交图层，经审核后发布；发布版本按 SHA-256 固定并提供 w3id.org 持久标识。读取无需账号与 API key。托管版地址 bharatlas.com，MCP 包发布于 npm。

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

- 182 个图层覆盖边界、选区、水体、环境、交通、卫生、财政等主题，各标注来源与许可
- 下载格式含 GeoParquet（181/181）、PMTiles、GeoJSON、KML、Shapefile，由 Cloudflare R2 分发
- MCP 服务器提供 19 个工具：读取图层、点定位、ground/surface 查询及 collect 地图协作
- REST API 支持 filter、group_by、point-in-polygon、nearby 等查询

## 适用场景

- 下载印度行政区、选区或水体边界做 GIS 分析（DuckDB、GeoPandas、QGIS）
- 在浏览器中定位自己所在的市镇选区并分享地图
- 通过 Claude 等 MCP 客户端用自然语言查询地理图层
- 用 collect 表单从手机收集野外点位并提交为新图层

## 场景标签

 · 领域:地理信息/开放数据

## 证据(README 行号)

> L29: bharatlas is an atlas of India's open geo layers, from the national boundary down to villages and city wards, with 
> L47: - **MCP server** (`bharatlas-mcp`): 19 tools for LLMs, for reading layers and for authoring collect maps. Also ship
> L84: `bharatlas-mcp` is a stdio MCP server published on npm and in the official MCP Registry as `io.github.sathya-sankar

## 星数曲线

```mermaid
xychart-beta
    title "urbanmorph/geodata 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-23", "2026-12-07"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 43, 44, 44]
```

2026-11-07 40 → 2026-12-07 44（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e916116a54c6` · [字段定义](../../DATASET.md)*
