# urbanmorph/geodata

⭐ 49 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/urbanmorph/geodata) · [官网](https://bharatlas.com) · 组织维护

**印度开放地理数据平台：浏览、下载图层并提供 MCP 服务器供 AI 助手查询**

bharatlas 汇集印度开放地理图层（行政区划、市镇 ward、水体、森林、交通、卫生、财政等 200+ 层），支持地图浏览、按 schema 过滤切片，并导出 Parquet/PMTiles/GeoJSON/KML/Shapefile。同一数据经 REST API 与 MCP 服务器（20 个工具，11 个托管版免 key）供 AI 助手读取、反馈与采集制图。社区可提交图层或用 collect 手机采集点位，提交经审核后发布；读取无需账号与 API key，发布版本以 SHA-256 固定并可引用。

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

- 200+ 印度开放地理图层，按主题组织并提供多格式下载（GeoParquet/PMTiles/GeoJSON 等）
- MCP 服务器提供 20 个工具，含托管端点（Streamable HTTP，无需 key）
- REST API 支持过滤、group_by、point-in-polygon 定位与 nearby 查询
- collect 子站支持无账号手机采集点线面，提交经审核入库

## 适用场景

- 查找并下载印度市镇 ward、行政区、河流等边界数据做分析
- 在 Claude 等 MCP 客户端中用自然语言查询印度地理图层
- 用 collect 设计表单从野外采集点位并整理成图层

## 场景标签

 · 领域:地理信息/开放数据

## 证据(README 行号)

> L29: bharatlas is an atlas of India's open geo layers, from the national boundary down to villages and city wards, with 
> L47: - **MCP server** (`bharatlas-mcp`): 20 tools for AI assistants, for reading layers, sending the user's feedback on 
> L84: `bharatlas-mcp` is a stdio MCP server published on npm and in the official MCP Registry as `io.github.sathya-sankar

## 星数曲线

```mermaid
xychart-beta
    title "urbanmorph/geodata 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 43 --> 50
    line [44, 45, 46, 47, 48, 49, 49]
```

2026-12-04 44 → 2027-01-02 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9e006ac5da1d` · [字段定义](../../DATASET.md)*
