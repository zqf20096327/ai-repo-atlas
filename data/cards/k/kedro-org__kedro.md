# kedro-org/kedro

⭐ 11,094 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/kedro-org/kedro) · [官网](https://kedro.org) · 组织维护

**面向数据科学团队的生产级数据/ML 流水线框架**

Kedro 是 LF AI & Data Foundation 托管的开源 Python 框架，用软件工程实践组织数据工程与数据科学流水线。核心机制包括基于 Cookiecutter Data Science 的项目模板、跨本地/网络文件系统、云对象存储与 HDFS 的数据目录（含数据与模型版本控制）、纯 Python 函数间依赖的自动解析与 Kedro-Viz 可视化、基于 pytest/Sphinx/ruff 的编码规范，以及面向 Argo、Prefect、Kubeflow、AWS Batch、Databricks 的部署支持。通过 PyPI、conda 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Data Catalog 支持多文件格式与文件系统的数据读写及版本控制
- Pipeline Abstraction 自动解析函数依赖并用 Kedro-Viz 可视化
- 提供 Argo/Prefect/Kubeflow/AWS Batch/Databricks 部署支持
- 提供 llms.txt、llms-full.txt 与 .md 后缀文档供 AI agent/LLM 读取

## 适用场景

- 把 Jupyter notebook 与一次性脚本重构为模块化可复现流水线
- 统一管理团队数据工程与数据科学项目的代码规范与协作
- 把流水线部署到单机或分布式及主流编排平台
- 让 AI agent 通过机器可读文档索引协助开发 Kedro 项目

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L20: Kedro is a toolbox for production-ready data engineering and data science pipelines. It uses software engineering b
> L22: Kedro is an open-source Python framework hosted by the LF AI & Data Foundation.

## 星数曲线

```mermaid
xychart-beta
    title "kedro-org/kedro 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 11056 --> 11097
    line [11059, 11060, 11062, 11064, 11065, 11066, 11069, 11073, 11075, 11076, 11077, 11082, 11084, 11085, 11086, 11087, 11088, 11093, 11092, 11094, 11094]
```

2026-11-24 11,059 → 2026-12-23 11,094（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `7ef1692e348e` · [字段定义](../../DATASET.md)*
