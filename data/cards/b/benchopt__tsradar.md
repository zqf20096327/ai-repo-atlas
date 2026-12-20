# benchopt/tsradar

⭐ 22 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/benchopt/tsradar) · [官网](https://benchopt.github.io/tsradar/) · 组织维护

**时间序列基础模型在多任务上的基准评测套件**

基于 benchopt 框架构建的时间序列基础模型（TSFM）评测基准，对模型在分类、预测、异常检测、事件检测等任务及多种数据集上进行统一评测，支持单变量/多变量/EEG 等模态与不同序列长度。通过 benchopt run 命令运行，可用参数限定求解器与数据集；开发依赖通过 objective/datasets/solvers/plots 的 requirements 声明，测试需要 conda 环境。MIT 许可，第三方数据与模型另有各自许可。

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

- 覆盖分类、预测、异常检测、事件检测四类评测任务
- 支持单变量/多变量/EEG 等多种模态与不同序列长度
- 基于 benchopt 框架的标准化评测流程
- 可通过命令行参数限定求解器与数据集

## 适用场景

- 在同一套数据集和任务上评测多个时间序列基础模型
- 复现时间序列基础模型对比实验
- 为新 TSFM 模型接入统一基准测试

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: This benchmark evaluates the performance of various time series foundation models (TSFM) on a range of datasets and 
> L6: The goal is to provide a benchmark that evaluate the models on:

## 星数曲线

```mermaid
xychart-beta
    title "benchopt/tsradar 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-20"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-12 21 → 2026-12-20 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `b3ea9782aa1f` · [字段定义](../../DATASET.md)*
