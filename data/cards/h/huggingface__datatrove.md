# huggingface/datatrove

⭐ 3,469 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/huggingface/datatrove) · 组织维护

**大规模文本数据处理的管道框架，面向 LLM 训练数据**

DataTrove 是一个用于大规模处理、过滤与去重文本数据的 Python 库，提供预置处理块（readers/writers/extractors/filters/stats/tokens/dedup）并支持自定义扩展。管道与执行平台解耦：同一管道可在本地、slurm 集群或 ray 集群上运行，内置任务断点续跑机制（记录已完成任务，重启时仅执行未完成部分）。需 Python 3.11+，通过 uv 安装，按 io/processing/s3/ray/inference 等 flavor 附加可选依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预置读取、写入、文本抽取、过滤、统计、tokenize、去重等处理块
- 管道平台无关：本地、slurm、ray 三种执行器，步骤无需修改
- 任务级断点续跑：记录完成状态，重启动仅运行未完成任务
- 支持多节点并行拆分任务（local_tasks/local_rank_offset）

## 适用场景

- 为 LLM 训练做大规模文本数据的过滤与去重
- 读取 commoncrawl warc 文件抽取文本并存到 s3
- 对大型 HF 数据集估算 token 总量并构建子集混合配比

## 场景标签

`MLOps` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: DataTrove is a library to process, filter and deduplicate text data at a very large scale. It provides a set of preb
> L5: DataTrove processing pipelines are platform-agnostic, running out of the box locally or on a slurm cluster. Its (rel

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/datatrove 星数(近 23 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 3423 --> 3473
    line [3427, 3429, 3430, 3431, 3434, 3437, 3438, 3439, 3441, 3442, 3443, 3446, 3447, 3448, 3449, 3453, 3456, 3458, 3460, 3463, 3466, 3469, 3469]
```

2026-11-21 3,427 → 2026-12-20 3,469（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5eb27237c659` · [字段定义](../../DATASET.md)*
