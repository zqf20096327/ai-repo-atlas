# urbanmorph/geodata

⭐ 44 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/urbanmorph/geodata) · [官网](https://bharatlas.com) · 组织维护

**面向开发者的印度开放地理数据目录，附 REST API 与 MCP 服务器**

bharatlas 汇集印度开放地理图层（截至 2026-11 共 182 层，含行政边界、城市 ward、水体、环境、交通、公共财政等），支持在 MapLibre 地图上浏览、按属性过滤切片，并以 GeoParquet/PMTiles/GeoJSON/KML/Shapefile 下载；数据经带日期的发布版与 w3id 持久标识符固定。同一数据经 REST API 提供 locate、nearby、group_by 等查询；`bharatlas-mcp` 提供 19 个工具供 LLM 读取图层与编辑 collect 地图，读工具无需密钥，另有托管 HTTP 端点与 Claude Code 插件形式。提交图层需经审核后上线。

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

- 182 个图层，覆盖国家边界到村庄/城市 ward 及水、环境、交通、卫生、财政等主题
- 每层可下载为 GeoParquet、PMTiles、GeoJSON、KML、Shapefile，并按 SHA-256 发布带日期的固定版本
- REST API 支持点内多边形定位、半径附近查询、group_by 求和与过滤切片导出
- MCP 服务器提供 19 个读写工具，读工具无需账户与 API key

## 适用场景

- 下载印度行政区划与 ward 边界做 GIS 或数据分析
- 在 Claude/ChatGPT 等 AI 助手中用自然语言查询地理图层
- 用 collect 表单从手机采集野外点位并投稿为公开图层
- 通过带永久标识符的发布版本引用数据做研究

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L29: bharatlas is an atlas of India's open geo layers, from the national boundary down to villages and city wards, with 
> L47: - **MCP server** (`bharatlas-mcp`): 19 tools for LLMs, for reading layers and for authoring collect maps. Also ship
> L51: bharatlas has 182 layers (checked 21 November 2026): the curated layers, plus the community submissions that have b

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ff45e881d869` · [字段定义](../../DATASET.md)*
