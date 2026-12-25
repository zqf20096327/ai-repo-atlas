# noahgift/devml

⭐ 28 · Jupyter Notebook · MIT · 推送 2026-12-24 · [GitHub](https://github.com/noahgift/devml) · [官网](https://paiml.com/) · 个人维护

**面向开发者/团队生产力的 GitHub 仓库统计与代码流失分析工具**

devml 是由 Pragmatic AI Labs 赞助的 Python 库与命令行工具（dml），可批量检出 GitHub 组织的全部仓库，将磁盘上的仓库树转换为 pandas DataFrame 并做统计分析。功能覆盖提交作者统计、活跃天数/活跃比率、按文件类型的代码流失（churn）统计、删除文件统计，并支持读取 IBM Engineering Workflow Manager 项目数据。需配置 GitHub OAuth token（config.json、API 或命令行选项传入），Python 3.6+，Jupyter notebook 路径依赖 SSH key 访问 GitHub。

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

- 批量检出 GitHub 组织全部仓库并转为 pandas DataFrame
- dml 命令行提供作者统计、活跃度、churn 与删除统计
- 支持 IBM Engineering Workflow Manager (RTC) 项目数据接入
- 提供 Jupyter notebook 示例做数据探索

## 适用场景

- 统计公司组织内所有仓库的提交作者与活跃度排名
- 按文件类型分析代码流失率，评估需要重构的热点文件
- 对比不同仓库（如 flask 与 cpython）的中位 churn 指标

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L4: Machine Learning, Statistics and Utilities around Developer Productivity
> L9: * Can checkout all repositories in Github
> L10: * Converts a tree of checked out repositories on disk into a pandas dataframe

## 星数曲线

```mermaid
xychart-beta
    title "noahgift/devml 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-26 28 → 2026-12-25 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `36c418abf480` · [字段定义](../../DATASET.md)*
