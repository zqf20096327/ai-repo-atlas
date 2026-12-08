# antvis/AVA

⭐ 1,709 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/antvis/AVA) · [官网](https://ava.antv.vision) · 组织维护 · 中文 README

**面向 AI agent 的 JavaScript 可视化分析框架，用自然语言分析数据**

以 npm 包与 CLI 形式发布的可视化分析技术框架，定位为 JavaScript 版 PandasAI。工作流覆盖数据接入、schema 检查、数据画像、语义定义、问题建议、分析与图表生成，并给出可核验的 SQL 与结果；本地执行，可自选执行引擎与模型端点。支持 CSV/JSON/Parquet/Excel 及多种数据库源，可发布基准测试，另提供 agent skill 安装方式（npx skills add）。需 Node.js 22.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 工作流：数据接入→画像→语义定义→建议→分析→可视化，SQL 与结果可核验
- 跨数据源连接：文件与数据库可在单一查询中 join
- 本地执行，可自选执行引擎与模型端点
- npm 安装或作为 agent skill 接入（npx skills add antvis/AVA）

## 适用场景

- 在应用或 agent 中用自然语言分析 CSV/数据库数据
- 分析时检查背后的查询与结果以核验答案
- 根据问题与数据自动生成对应图表

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L25: AVA (AVA examples Visual Analytics) is a technology framework designed for more convenient visual analytics. **A** 
> L28:  AVA agent workflow: data access, schema inspection, profiling, metric definitions, analysis, visualization, and fo
> L32: > **Think of AVA as PandasAI for JavaScript. 💬📊🤖**

## 星数曲线

```mermaid
xychart-beta
    title "antvis/AVA 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1603 --> 1712
    line [1612, 1616, 1623, 1628, 1632, 1633, 1637, 1659, 1663, 1666, 1669, 1670, 1671, 1673, 1675, 1676, 1677, 1678, 1684, 1689, 1695, 1697, 1700, 1703, 1703]
```

2026-11-08 1,612 → 2026-12-08 1,703（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `148e48abec2f` · [字段定义](../../DATASET.md)*
