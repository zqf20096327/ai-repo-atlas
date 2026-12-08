# antvis/AVA

⭐ 1,703 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/antvis/AVA) · [官网](https://ava.antv.vision) · 组织维护 · 中文 README

**面向 AI agent 的 JavaScript 自然语言数据分析与可视化框架**

由 antvis 维护的 JavaScript 可视化分析框架，自称 AI-native，定位为 JavaScript 版 PandasAI。工作流覆盖数据接入、schema 检查、数据画像、语义定义、问题建议、自然语言分析、可视化与追问，并生成可核验的 SQL 与结果。支持 CSV/JSON/Parquet/Excel 及 SQLite/MySQL/PostgreSQL/ClickHouse 等多数据源联合查询，可本地选择执行引擎与模型端点，提供 npm 库、CLI 与 agent skill 三种使用方式，附公开基准评测。需 Node.js 22.13+。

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

- load→schema/profile/semantic→suggest→analyze→visualize 的完整分析工作流
- 支持 CSV/Excel/Parquet 等文件与 MySQL/PostgreSQL/ClickHouse/Snowflake 等数据库接入
- 提供 CLI 命令行与 npx skills add 的 agent skill 集成方式
- 附 DataBench 与 Spider2-Lite 基准评测结果

## 适用场景

- 在 Node.js 应用中接入自然语言数据分析能力
- 让 AI agent 执行带可核验 SQL 的数据工作流
- 对 CSV/数据库数据进行自动画像与图表可视化

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L25: AVA (AVA examples Visual Analytics) is a technology framework designed for more convenient visual analytics. **A** 
> L32: > **Think of AVA as PandasAI for JavaScript. 💬📊🤖**
> L34: > It brings natural-language data analysis and visualization to your apps and AI agents.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `81034d723b1f` · [字段定义](../../DATASET.md)*
