# antvis/AVA

⭐ 1,751 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/antvis/AVA) · [官网](https://ava.antv.vision) · 组织维护 · 中文 README

**给开发者与 AI agent 提供自然语言数据分析与可视化**

面向 JavaScript/TypeScript 的可视化分析框架，定位为 JavaScript 版 PandasAI。工作流覆盖数据接入、schema 检查与 profiling、语义定义、问题建议、自然语言分析（生成可核验的 SQL 与结果）、图表生成（GPT-Vis）。支持本地执行并自选模型端点，agent 集成时由 agent 推理、AVA 执行数据工作流。需 Node.js 22.13+，提供 CLI、agent skill 安装方式，在 DataBench 与 Spider2-Lite 上发布评测结果。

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

- 自然语言分析生成可核验的 SQL 与结果
- 跨数据源查询：文件与数据库可 join 在单一查询中
- 基于问题与数据生成图表（GPT-Vis）
- 提供 CLI 与 agent skill（npx skills add）两种使用方式

## 适用场景

- 在应用中接入自然语言数据探索与图表生成
- 让 AI agent 执行数据访问、分析与可视化工作流
- 用业务语义定义校准分析口径并做基准评测

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L25: AVA (AVA examples Visual Analytics) is a technology framework designed for more convenient visual analytics. **A** 
> L32: > **Think of AVA as PandasAI for JavaScript. 💬📊🤖**
> L59:  Your agent reasons; AVA executes the data workflow.

## 星数曲线

```mermaid
xychart-beta
    title "antvis/AVA 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1663 --> 1759
    line [1671, 1673, 1675, 1676, 1677, 1678, 1684, 1689, 1695, 1697, 1700, 1703, 1709, 1719, 1723, 1724, 1728, 1731, 1733, 1737, 1740, 1739, 1745, 1751]
```

2026-11-24 1,671 → 2026-12-23 1,751（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3e67c44df8b4` · [字段定义](../../DATASET.md)*
