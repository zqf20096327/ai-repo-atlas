# antvis/AVA

⭐ 1,740 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/antvis/AVA) · [官网](https://ava.antv.vision) · 组织维护 · 中文 README

**AI 原生可视化分析框架：为应用与 agent 提供自然语言数据分析**

面向 JavaScript/TypeScript 的可视化分析技术框架，A 代表 AI 原生、自动化与增强，VA 代表 Visual Analytics。核心工作流为五步：加载数据源、检查结构与质量并添加业务语义定义、推荐分析问题、执行自然语言分析、生成图表。支持跨 CSV/JSON/Excel/Parquet 及多种数据库的联合查询，分析在本地执行且可指定模型端点，发布基准测试结果。可通过 npm 库、CLI 或 agent 技能（npx skills add）三种方式使用，自称类似 JavaScript 版 PandasAI。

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

- 五步分析流水线：load → explore（schema/profile/semantic）→ suggest → analyze → visualize
- 跨数据源联合查询：文件（CSV/JSON/Excel/Parquet）与数据库（MySQL/PostgreSQL/ClickHouse 等）
- 本地执行，可自选运行位置与模型端点
- 发布 DataBench 与 Spider2-Lite 基准评测，附带 agent 技能安装方式

## 适用场景

- 在应用中嵌入自然语言数据分析与图表生成
- 让 AI agent 调用数据工作流，agent 负责推理、AVA 负责执行
- 对 CSV/数据库等多源数据做探查、指标定义与可视化

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L25: AVA (AVA examples Visual Analytics) is a technology framework designed for more convenient visual analytics. **A** 
> L32: > **Think of AVA as PandasAI for JavaScript. 💬📊🤖**
> L59:  Your agent reasons; AVA executes the data workflow.

## 星数曲线

```mermaid
xychart-beta
    title "antvis/AVA 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1656 --> 1747
    line [1663, 1666, 1669, 1670, 1671, 1673, 1675, 1676, 1677, 1678, 1684, 1689, 1695, 1697, 1700, 1703, 1709, 1719, 1723, 1724, 1728, 1731, 1733, 1737, 1740]
```

2026-11-19 1,663 → 2026-12-18 1,740（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d1ab288bab96` · [字段定义](../../DATASET.md)*
