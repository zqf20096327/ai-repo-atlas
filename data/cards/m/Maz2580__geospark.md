# Maz2580/geospark

⭐ 20 · Python · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/Maz2580/geospark) · [官网](https://geospark.terrascout.app) · 个人维护

**为 LLM 提供可验证空间计算工具的 MCP 服务与 Python 库**

GeoSpark 用几何引擎（pyproj/Shapely）与官方大地测量网格计算测地距离、拓扑关系、基准与高程转换、地理编码、路径规划等空间问题，结果附带来源、许可、单位与警告，并给出 ok/partial/cannot_answer 状态；无法可靠计算时返回错误而非估算。提供 Python 库、CLI、59 个操作的 REST API、MCP 服务器（托管版 21 个工具、本地版 25 个只读工具）与网页界面，可单机自托管并搭配本地模型零 API 成本运行，Apache-2.0 许可，附 535 题可复现基准与约 1,250 个离线测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器（托管 21 工具/本地 25 只读工具）与 59 操作的 REST API
- 结果附带来源、许可、单位、警告及 ok/partial/cannot_answer 状态
- 数据集检查：矢量文件、LiDAR 点云、高程模型的 CRS/基准/单位错误诊断
- 单机自托管：Valhalla 路由、Overpass OSM 副本与官方大地网格共处一个数据目录

## 适用场景

- 让 Claude 等 MCP 客户端调用精确的空间计算而非估算
- 检查自有矢量/LiDAR/DEM 数据的坐标系与高程基准错误
- 自托管一套带本地模型的零 API 成本空间问答服务
- 复现 GeoSpark Bench 上各模型的空间推理评测

## 场景标签

 · 领域:地理空间/LLM 工具服务

## 证据(README 行号)

> L12: GeoSpark provides language models with tools that **compute** spatial answers rather than estimate
> L88: |**Interfaces**|Python library, command-line interface (`geospark …`), REST API (59 documented operations, referenc
> L107: **Hosted MCP server.** In Claude or any MCP client, add a custom connector with the following URL

## 星数曲线

```mermaid
xychart-beta
    title "Maz2580/geospark 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `14243049a113` · [字段定义](../../DATASET.md)*
