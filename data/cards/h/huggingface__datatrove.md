# huggingface/datatrove

⭐ 3,453 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/huggingface/datatrove) · 组织维护

**为 LLM 训练数据提供大规模文本处理、过滤与去重流水线库**

DataTrove 是一个 Python 库，用于大规模处理、过滤和去重文本数据，提供读取、写入、抽取、过滤、统计、分词、去重等预置流水线块，并支持自定义步骤。流水线与执行平台解耦：同一 pipeline 可通过 LocalPipelineExecutor、SlurmPipelineExecutor、RayPipelineExecutor 在本地多进程或集群上运行，并跟踪已完成任务以支持断点重跑。安装要求 Python 3.11+，通过 uv sync 及可选 extras 安装 io/processing/s3/ray 等功能组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预置 readers/writers/extractors/filters/stats/tokens/dedup 七类流水线块
- 平台无关执行器：本地、Slurm 集群、Ray 集群三种环境运行同一 pipeline
- 任务级完成标记与断点重跑（skip_completed，仅执行未完成任务）
- 通过 fsspec 支持本地、远程及其他文件系统，含 FineWeb 数据集完整复现示例

## 适用场景

- 处理 Common Crawl dump 提取文本并保存到 s3，在 slurm 上运行
- 对大规模文本数据做 minhash/句子级/精确子串去重
- 为 LLM 训练构建约 100B token 的数据子集与配比混合
- 统计大型 HF 数据集的 token 总量并生成打乱子采样

## 场景标签

`MLOps` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: DataTrove is a library to process, filter and deduplicate text data at a very large scale. It provides a set of preb
> L5: DataTrove processing pipelines are platform-agnostic, running out of the box locally or on a slurm cluster. Its (rel
> L87: Pipelines are platform-agnostic, which means that the same pipeline can smoothly run on different execution environ

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/datatrove 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3416 --> 3456
    line [3419, 3420, 3421, 3422, 3425, 3427, 3429, 3430, 3431, 3434, 3437, 3438, 3439, 3441, 3442, 3443, 3446, 3447, 3448, 3449, 3453, 3453]
```

2026-11-12 3,419 → 2026-12-11 3,453（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8c645695450d` · [字段定义](../../DATASET.md)*
