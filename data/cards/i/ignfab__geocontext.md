# ignfab/geocontext

⭐ 35 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/ignfab/geocontext) · 组织维护

**让 AI 助手查询法国 IGN 地理数据的 MCP 服务器**

Geocontext 是一个 MCP 服务器，作为 AI 助手与法国 IGN Géoplateforme 地理服务之间的中间层：不托管数据、无需本地下载，按需调用地理编码、高程、路径计算、WFS 图层查询等服务，并在服务端做过滤与结构化以减少传给模型的 token。提供托管 HTTP 实例和本地 npx 运行两种方式，通过 Claude Desktop、Cursor 等 MCP 客户端使用。目前为 IGNfab 内的孵化原型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13 个 MCP 工具：geocode、altitude、distance、行政区划、地籍、PLU、SUP、WFS 图层查询/计数/下载等
- 无需下载数据，直接调用 Géoplateforme 在线服务
- 服务端过滤与结构化以限制传给 LLM 的 token 量
- 提供远程 HTTP 实例与本地 npx 两种运行方式

## 适用场景

- 用自然语言查询法国地址、行政区划与地籍信息
- 统计某区域内满足条件的地物（如高建筑物数量）
- 查询城市规划和土地役权文档
- 计算等时圈或路径时间以辅助位置类问题

## 场景标签

 · 领域:地理信息/MCP 基础设施

## 证据(README 行号)

> L7: **Geocontext** est un serveur MCP qui permet aux assistants IA d’interroger les données géographiques françaises de 
> L136: Geocontext agit comme un intermédiaire entre un assistant compatible MCP et les services de la Géoplateforme IGN.
> L151: - 🧪 Ce projet est un **prototype en incubation** au sein d'IGNfab, basé sur un prototype antérieur désormais archi

## 星数曲线

```mermaid
xychart-beta
    title "ignfab/geocontext 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-09"]
    y-axis "stars" 29 --> 36
    line [30, 32, 33, 34, 35, 35]
```

2026-11-10 30 → 2026-12-09 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0f8235b7b706` · [字段定义](../../DATASET.md)*
