# cyanheads/openstreetmap-mcp-server

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/cyanheads/openstreetmap-mcp-server) · [官网](https://www.npmjs.com/package/@cyanheads/openstreetmap-mcp-server) · 个人维护

**面向 AI agent 的 OpenStreetMap 地理编码与空间查询 MCP 服务器**

通过 MCP 协议提供 6 个工具，接入 Nominatim 与 Overpass API：地名/地址转坐标、坐标反解地址、按 ID 查询 OSM 对象、按半径/边界框/行政边界过滤要素、以及运行原始 Overpass QL 查询。支持 stdio 与 Streamable HTTP 两种传输、可插拔认证（none/jwt/oauth）与多种存储后端，内置限速（Nominatim 每秒一次）、结果缓存、分页与端点故障切换，并提供公共托管实例。供 MCP 客户端（如 Claude Desktop、Cursor、VS Code）中的 agent 调用使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个工具覆盖地理编码、反地理编码与 Overpass 空间查询
- 支持 stdio 与 Streamable HTTP 传输及可插拔认证
- Nominatim 限速、10 分钟结果缓存与 Overpass 端点故障切换
- 提供公共托管服务器 URL

## 适用场景

- 让 AI agent 把自然语言中的地名解析为坐标与结构化地址
- 查询某点周边或某城市边界内的 OSM 要素
- 运行自定义 Overpass QL 获取原始 OSM 数据

## 场景标签

 · 领域:地图/位置服务/AI agent 工具

## 证据(README 行号)

> L2:  Geocode, reverse geocode, and run Overpass spatial queries on OpenStreetMap data via MCP. STDIO or Streamable HTTP.
> L15: OpenStreetMap data through Nominatim and the Overpass API. Geocode places and addresses, resolve coordinates to the
> L78: Built on `@cyanheads/mcp-ts-core`: stdio and Streamable HTTP transports, pluggable auth (`none` / `jwt` / `oauth`),

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/openstreetmap-mcp-server 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-06 10 → 2026-12-11 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2000147cff51` · [字段定义](../../DATASET.md)*
