# m3dev/gokart

⭐ 345 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/m3dev/gokart) · [官网](https://gokart.readthedocs.io/en/latest/) · 组织维护

**为 ML 流水线开发提供可复现性与任务依赖管理的 Luigi 封装库**

基于 luigi 的 Python 机器学习流水线框架，面向构建 ML 批处理任务。将每个 Task 的输出数据、模块版本、随机种子、参数等元数据连同哈希存入 pkl 文件，参数变更时自动重跑；任务间通过中间文件交换数据并支持 GCS/S3 存储；提供 pandas 列检查、种子自动固定、redis 并行任务锁。README 亦列明限制：不支持内存中并行/并发执行、不支持任务可视化、非实验管理工具（结果管理交由 Thunderbolt）。通过 pip 安装。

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

- Task 元数据（输出、模块版本、随机种子、参数）哈希存入 pkl
- 参数变更时自动重跑流水线
- 支持 GCS/S3 存储中间结果，redis 任务锁支持并行
- pandas.DataFrame I/O 列检查与类型注解流水线示例

## 适用场景

- 构建需要可复现性的机器学习批处理流水线
- 管理带依赖关系的多阶段数据/模型训练任务
- 团队协作开发中约束流水线代码规范

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: Gokart solves reproducibility, task dependencies, constraints of good code, and ease of use for Machine Learning Pip
> L23: - Support GCS and S3 as a data store for intermediate results of Tasks in the pipeline.
> L107: gokart is a wrapper for luigi. Thanks to luigi and dependent projects!

## 星数曲线

```mermaid
xychart-beta
    title "m3dev/gokart 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 342 --> 346
    line [343, 344, 345, 345]
```

2026-12-03 343 → 2027-01-02 345（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `feb3c3803dd1` · [字段定义](../../DATASET.md)*
