# codelibs/search-ann-benchmark

⭐ 10 · Python · 推送 2026-12-23 · [GitHub](https://github.com/codelibs/search-ann-benchmark) · 组织维护

**对多平台 ANN 搜索算法做性能评测比较的 Python CLI 基准套件**

一个 Python CLI 基准工具，通过 Docker 拉起 12 种支持 ANN 的搜索系统（Qdrant、Elasticsearch、OpenSearch、Milvus、Weaviate 等），对近似最近邻搜索的效率与准确性进行评测比较。预置三档目标配置（10 万至 500 万条、768 维、不同 HNSW 参数），支持查看各引擎量化选项（int8/int4/pq/bbq 等），结果写入 results.json。依赖 Docker、Python 3.10+ 与 uv 包管理器，可通过 GitHub Actions 运行小数据集版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 12 种 ANN 搜索引擎的统一评测接口（run/list-engines/show-config 等子命令）
- 预置 100k/1m/5m 三档数据集配置及 HNSW 参数
- 列出各引擎支持的量化模式（int8、pq、bbq 等）
- 结果保存为 results.json 并提供结果对比页面

## 适用场景

- 在选型向量数据库前，对多个引擎跑相同的 ANN 基准进行比较
- 用小数据集配置快速验证某引擎的检索性能
- 评估量化选项对响应时间和精度的影响

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: This repository contains a Python CLI tool to evaluate and compare the efficiency and accuracy of ANN searches acros
> L9: This benchmarking suite aims to provide an empirical basis for comparing the performance of several popular ANN-enab
> L15: |Qdrant|1.21.0|Run Qdrant|

## 星数曲线

```mermaid
xychart-beta
    title "codelibs/search-ann-benchmark 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `24ae19a013de` · [字段定义](../../DATASET.md)*
