# ciaren-labs/Ciaren

⭐ 38 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/ciaren-labs/Ciaren) · [官网](https://ciaren.com) · 组织维护

**本地优先的可视化 ETL 工具，支持提示词生成数据流水线**

开源、本地运行的可视化 ETL 与数据流水线构建器：拖拽节点完成清洗、转换、数据质量校验与轻量机器学习流程，每个节点可实时预览数据，支持调度运行，并可将流程导出为独立的 pandas/Polars Python 代码或 Jupyter notebook。核心无需模型 API key；可选的 Flow assistant 使用用户自备的 provider key 生成流程提案，需用户确认后才应用。插件机制支持自定义节点、连接器与 ML 模型类型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拖拽式可视化构建 ETL 与 ML 流水线，节点级实时数据预览
- 流程导出为独立 pandas/Polars Python 代码或 Jupyter notebook
- 提示词生成流程的 Flow assistant，需用户确认后应用，可回溯撤销
- 插件架构：自定义节点、连接器、ML 模型类型可独立打包分发

## 适用场景

- 清洗、重塑并校验数据集，导出为可读的 pandas/Polars 代码
- 把 Jupyter 中的探索性数据流程转为可重复、可调度的流水线
- 本地训练轻量机器学习模型并配合 MLflow 追踪
- 作为插件作者分发自定义数据节点与连接器

## 场景标签

`工作流自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source visual ETL on your machine. Wire the flow, run it on pandas or Polars, export the Python.
> L53: Ciaren is also a visual ETL tool on its own. You drag nodes onto a canvas to load, clean, join, validate and transf

## 星数曲线

```mermaid
xychart-beta
    title "ciaren-labs/Ciaren 星数(近 3 点)"
    x-axis ["2026-11-14", "2026-12-12", "2026-12-13"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-14 37 → 2026-12-13 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3e73348e537a` · [字段定义](../../DATASET.md)*
