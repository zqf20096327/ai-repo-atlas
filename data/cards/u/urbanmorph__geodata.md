# urbanmorph/geodata

⭐ 48 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/urbanmorph/geodata) · [官网](https://bharatlas.com) · 组织维护

**印度开放地理数据目录：200+ 图层可浏览下载，并附 MCP 服务器**

bharatlas 将印度各级开放地理图层（国界到村级、水务、环境、交通、健康、财政等）集中到一个网站：每层可在 MapLibre 地图上查看、按 schema 过滤切片，并以 Parquet/PMTiles/GeoJSON/KML/Shapefile 整体下载；同一数据经 REST API 与 MCP 服务器暴露给 LLM。读取无需账号和 API key，社区提交的图层经审核后收录，发布版本以 SHA-256 固定并提供 w3id 永久引用地址。MCP 服务器共 20 个工具，其中 11 个有托管版本。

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

- 200+ 开放图层按边界、水务、环境、交通等主题组织，多源备选并标注来源与许可
- 支持 Parquet/PMTiles/GeoJSON/KML/Shapefile 下载与按过滤条件切片导出
- MCP 服务器提供 20 个工具（读取、反馈、collect 地图创作），发布于 npm 与 MCP Registry
- REST API 提供 point-in-polygon 定位、nearby 半径查询、/ground、/surface 等接口

## 适用场景

- 下载印度行政区划/河流/设施等图层做 GIS 分析
- 让 AI 助手通过 MCP 查询图层、定位坐标所在选区或 ward
- 用 collect 表单从手机采集野外点位并提交为社区图层
- 引用带 SHA-256 与 w3id 永久地址的固定版本数据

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
    x-axis ["2026-11-25", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 47, 48, 48]
```

2026-11-25 44 → 2026-12-24 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4c8c5a4c365b` · [字段定义](../../DATASET.md)*
