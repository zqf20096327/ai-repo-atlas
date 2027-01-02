# aiondemand/aiondemand

⭐ 41 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/aiondemand/aiondemand) · [官网](https://aiondemand.github.io/aiondemand/) · 组织维护

**AIoD 平台 Python SDK：从字符串 ID 实例化模型并检索 AI 资源**

aiondemand 是 AI-on-Demand（AIoD）平台的 Python SDK：通过 `aiod.get(id)` 从字符串描述直接构建机器学习对象，覆盖 scikit-learn、xgboost、lightgbm、sktime、skpro 等索引库，支持流水线与组合结构，缺失依赖时返回提示错误；同时提供 Python API 检索论文、项目、数据集、模型等元数据目录，结果以 Pandas dataframe 或 JSON 返回，并可查询 elastic search 端点。市场共享功能与 Web 界面尚在开发中。由 EU Horizon Europe 项目（AI4EUROPE）资助开发，MIT 许可，从 PyPI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `aiod.get(id)` 从字符串 ID 跨生态实例化模型
- 跨平台元数据目录检索：论文/项目/数据集/模型
- 索引 scikit-learn、xgboost、lightgbm、sktime 等 12 个库
- 检索结果返回 Pandas dataframe 或 JSON，支持 elastic search 查询

## 适用场景

- 用字符串 ID 快速实例化分类器、时间序列等模型
- 以 Python API 浏览 AIoD 平台的数据集与论文
- 把模型规格以字符串形式分享给他人复现

## 场景标签

 · 领域:AI 资源平台/SDK

## 证据(README 行号)

> L3: * quick instantiation of AI models from string IDs across the ecosystem
> L4: * cross-platform metadata catalogue for papers, projects, datasets, models

## 星数曲线

```mermaid
xychart-beta
    title "aiondemand/aiondemand 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 37 --> 42
    line [38, 41, 41]
```

2026-12-04 38 → 2027-01-02 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8297cfcabb35` · [字段定义](../../DATASET.md)*
