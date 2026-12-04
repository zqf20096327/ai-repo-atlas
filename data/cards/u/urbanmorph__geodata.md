# urbanmorph/geodata

⭐ 44 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/urbanmorph/geodata) · [官网](https://bharatlas.com) · 组织维护

**印度开放地理数据目录：182 个图层浏览下载，并提供 LLM MCP 服务器**

bharatlas 汇集印度的开放地理图层，从国家边界到村庄、城市 ward，以及水系、环境、基础设施、交通、卫生、农业、公共财政等主题，共 182 个图层。每个图层可在 MapLibre 地图上浏览、按 schema 过滤切片，并整层下载为 GeoParquet、PMTiles、GeoJSON、KML、Shapefile。同一数据通过 REST API 和 MCP 服务器（npm 包 bharatlas-mcp，19 个工具）提供，读取无需账号和 API key；社区可提交图层或用 collect 工具从手机采集点线面，提交经审核后上线。发布版本按 SHA-256 固定并带 w3id 永久地址。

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

- 182 个印度开放地理图层，按边界、水系、环境、交通等主题组织
- 每层支持 GeoParquet/PMTiles/GeoJSON/KML/Shapefile 多格式下载与过滤切片导出
- MCP 服务器提供 19 个工具（10 个只读），托管端点无需安装、无 key
- 发布版本按 SHA-256 固定，附 w3id.org 永久引用地址

## 适用场景

- 为印度城市或行政边界的分析项目下载 GeoParquet 数据
- 让 AI 助手通过 MCP 查询行政边界、定位坐标所在 ward
- 在浏览器预览校验本地 GeoJSON/KML/GPX/Parquet 文件
- 用 collect 设计表单从野外手机采集地理点线面数据

## 场景标签

 · 领域:地理空间/开放数据

## 证据(README 行号)

> L29: bharatlas is an atlas of India's open geo layers, from the national boundary down to villages and city wards, with 
> L47: - **MCP server** (`bharatlas-mcp`): 19 tools for LLMs, for reading layers and for authoring collect maps. Also ship
> L51: bharatlas has 182 layers (checked 21 November 2026): the curated layers, plus the community submissions that have b

## 星数曲线

```mermaid
xychart-beta
    title "urbanmorph/geodata 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-23", "2026-12-04"]
    y-axis "stars" 39 --> 45
    line [41, 40, 41, 42, 43, 44, 44]
```

2026-11-01 41 → 2026-12-04 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6c09b8d75a46` · [字段定义](../../DATASET.md)*
