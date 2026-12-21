# ciaren-labs/Ciaren

⭐ 38 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/ciaren-labs/Ciaren) · [官网](https://ciaren.com) · 组织维护

**本地运行的可视化 ETL 工具，拖拽建数据/ML 流水线并导出 Python 代码**

开源的单机可视化 ETL 与数据流水线构建器：以节点画布方式完成数据加载、清洗、转换、质量校验与机器学习流程，每一步可预览真实行数据，支持调度、运行历史、REST API 与 webhook 触发。每个流程可导出为独立 pandas/Polars 脚本或 Jupyter notebook，脱离本工具运行。数据存储在本地，无需账号即可使用。Flow assistant 为可选功能，需自备 provider API key，数据行不会被发送。面向数据处理工程师、数据科学家与分析师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 拖拽式节点画布，覆盖 CSV/Excel/Parquet/SQL/S3 等输入输出
- 流程可导出为独立 pandas/Polars 脚本或 Jupyter notebook
- 内置 ML 节点：训练、交叉验证、预测、评估与 MLflow 跟踪
- 可选 AI assistant：自然语言生成流程草稿，应用前需人工确认

## 适用场景

- 可视化管理日常数据清洗与转换流程并定时运行
- 从画布原型导出 Python 代码纳入正式项目
- 在单机上完成含特征工程与模型训练的数据科学流程
- 通过自然语言描述快速起草数据流程

## 场景标签

`工作流自动化` `代码生成` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L40: working flows are seeded on first start. No account or model API key is needed. The
> L204: ## AI Flow Assistant (Optional)

## 星数曲线

```mermaid
xychart-beta
    title "ciaren-labs/Ciaren 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-12", "2026-12-21"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-22 37 → 2026-12-21 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `55cd28f4ca3c` · [字段定义](../../DATASET.md)*
