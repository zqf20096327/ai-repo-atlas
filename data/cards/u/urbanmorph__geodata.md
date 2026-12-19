# urbanmorph/geodata

⭐ 47 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/urbanmorph/geodata) · [官网](https://bharatlas.com) · 组织维护

**印度开放地理数据目录，配 MCP 服务器供 AI 查询**

bharatlas 汇集 200+ 印度开放地理图层（边界、市政 ward、河流、森林、基础设施等），支持地图浏览、按属性切片过滤，并可下载为 GeoParquet/PMTiles/GeoJSON/KML/Shapefile。数据同时通过 REST API 与 stdio/托管 MCP 服务器（20 个工具）暴露给 LLM 助手；社区可在 collect 工具上采集点线面并经审核后提交图层。阅读无需账号与 API key，发布版本按 SHA-256 固定并可长期引用。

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

- 200+ 图层，覆盖行政区划到城市 ward、水体、环境、交通、医疗教育等主题
- 每个图层可下载为 GeoParquet/PMTiles/GeoJSON/KML/Shapefile 多格式
- MCP 服务器提供 20 个工具（读取、反馈、采集制图），另有免安装托管端点
- REST API 支持 group_by 汇总、point-in-polygon 定位与 nearby 查询

## 适用场景

- 查找并下载印度某城市的 ward 或村庄边界数据做分析
- 在 DuckDB/GeoPandas/QGIS 中直接读取 GeoParquet 图层
- 让 Claude 等 MCP 助手按主题检索并汇总地理图层
- 用 collect 表单从手机采集野外点位并提交为公开图层

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: India's open geo data in one place: browse, filter and download curated layers, look up your ward, share your own ma
> L29: bharatlas is an atlas of India's open geo layers, from the national boundary down to villages and city wards, with 
> L47: - **MCP server** (`bharatlas-mcp`): 20 tools for AI assistants, for reading layers, sending the user's feedback on 

## 星数曲线

```mermaid
xychart-beta
    title "urbanmorph/geodata 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 42 --> 48
    line [43, 44, 45, 46, 47, 47]
```

2026-11-20 43 → 2026-12-19 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `476b61f5725d` · [字段定义](../../DATASET.md)*
