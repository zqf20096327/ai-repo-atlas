# process-intelligence-solutions/pm4py

⭐ 1,108 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/process-intelligence-solutions/pm4py) · [官网](https://processintelligence.solutions/pm4py) · 组织维护

**给流程分析师与开发者提供 Python 流程挖掘算法库**

PM4Py 是由 Process Intelligence Solutions GmbH 开发维护的 Python 库，提供流程挖掘领域的算法与工具，用于探索、分析和优化业务流程。功能以可选 extras 方式组织：日历工时计算、远程日志读取、漂移检测与流程版本聚类、LLM API 查询、轨迹聚类与分类、OCEL 对象事件日志验证、Polars DataFrame 流程挖掘、交互式可视化及 Windows 事件日志读取。默认线性规划求解器为 SciPy，可选 PuLP；安装指引、教程与完整文档托管在官网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供流程挖掘算法与工具的 Python 库
- 按 extras 组织可选功能：llm、ml、ocel、polars、drift 等
- SciPy 为默认线性规划求解器，可选 PuLP 并适配 3.x/4.x
- 依赖许可清单完整收录于 third_party/ 目录

## 适用场景

- 从事件日志中分析和优化业务流程
- 用 Polars DataFrame 做流程挖掘过滤与富化
- 对 OCEL 对象事件日志做 JSON 校验与 Parquet 导入导出
- 做轨迹聚类、分类与流程漂移检测

## 场景标签

 · 领域:数据挖掘/业务流程分析

## 证据(README 行号)

> L8: PM4Py is a Python library providing state-of-the-art algorithms and tools for process mining.
> L33: |`ml`|pyemd, scikit-learn|Trace clustering and classification|

## 星数曲线

```mermaid
xychart-beta
    title "process-intelligence-solutions/pm4py 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1081 --> 1110
    line [1083, 1084, 1085, 1084, 1086, 1090, 1092, 1094, 1095, 1098, 1099, 1100, 1101, 1102, 1103, 1104, 1105, 1106, 1108]
```

2026-11-27 1,083 → 2026-12-26 1,108（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bf60ba80d3b1` · [字段定义](../../DATASET.md)*
