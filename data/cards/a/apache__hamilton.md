# apache/hamilton

⭐ 2,660 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/apache/hamilton) · [官网](https://hamilton.apache.org/) · 组织维护

**给数据团队用 Python 函数定义可测试、可追溯的数据转换 DAG**

一个轻量级 Python 库，用于构建数据转换的有向无环图（DAG）：用户以带参数依赖的普通 Python 函数定义节点，库自动装配并可视化 DAG。DAG 定义与执行分离，可在脚本、notebook、Airflow、FastAPI 等任意 Python 环境运行；提供 @config.when 环境切换、@check_output 数据校验、lineage/tracing 记录，并附带 UI 组件自动填充数据目录、跟踪执行以供排错。适用于 ETL、ML 工作流、LLM 应用与 RAG 系统的数据流组织；不含循环/条件逻辑，相关场景由姊妹库 Burr 承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 用 Python 函数参数声明依赖，自动构建并可视化 DAG
- @check_output 输出校验与 SchemaValidator 数据模式验证
- 附带 UI：数据目录、lineage/tracing 与执行跟踪，可本地或 Docker 自托管
- DAG 与基础设施解耦，可在脚本/notebook/Airflow/FastAPI 复用

## 适用场景

- 把散落的 Python 数据处理脚本重构成可测试的模块化管道
- 管理特征工程与 ML 工作流中的数据血缘和元数据
- 为 LLM/RAG 应用的数据流提供结构化与执行跟踪
- 数据科学与工程团队协作调试生产管道

## 场景标签

`工作流自动化` `MLOps` · 领域:效率与自动化

## 证据(README 行号)

> L32: Apache Hamilton (incubating) is a lightweight Python library for directed acyclic graphs (DAGs) of data transformat
> L40: Apache Hamilton brings modularity and structure to any Python application moving data: ETL pipelines, ML workflows,
> L42: > Apache Hamilton is great for DAGs, but if you need loops or conditional logic to create an LLM agent or a simulat

## 星数曲线

```mermaid
xychart-beta
    title "apache/hamilton 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2635 --> 2662
    line [2637, 2642, 2643, 2646, 2652, 2654, 2655, 2657, 2658, 2659, 2660, 2659, 2660, 2660]
```

2026-12-03 2,637 → 2027-01-02 2,660（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `feb9b45e8aa8` · [字段定义](../../DATASET.md)*
