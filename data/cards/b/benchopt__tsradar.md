# benchopt/tsradar

⭐ 22 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/benchopt/tsradar) · [官网](https://benchopt.github.io/tsradar/) · 组织维护

**基于 benchopt 的时间序列基础模型跨任务基准**

该仓库是一个时间序列基础模型（TSFM）评测基准，构建于 benchopt 框架之上，在统一的数据集与任务集合上运行各模型作为求解器，任务覆盖分类、预测、异常检测与事件检测，支持单变量、多变量、EEG 等多种模态与不同序列长度。安装依赖 benchopt 的 pip 包并 clone 本基准仓库运行；开发者可按文档添加模型或数据集，依赖通过 objective/dataset/solver 的 requirements 属性声明，测试需 conda 环境。仓库代码以 MIT 许可发布，所下载的第三方模型与数据集许可需单独遵守。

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

- 在统一框架下评测时间序列基础模型的 4 类任务
- 支持单变量/多变量/EEG 等多模态与不同序列长度
- 通过 benchopt CLI 限定求解器与数据集运行
- 提供文档与贡献指南说明如何添加模型和数据集

## 适用场景

- 我想在多个时间序列数据集上比较不同基础模型的表现
- 我想把自己的 TSFM 模型作为 solver 接入基准
- 我想评估模型在异常检测或事件检测等任务上的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: This benchmark evaluates the performance of various time series foundation models (TSFM) on a range of datasets and 
> L23:  $ benchopt run benchmark_tsfm

## 星数曲线

```mermaid
xychart-beta
    title "benchopt/tsradar 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-22"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-12 21 → 2026-12-22 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `62caa6ad16b9` · [字段定义](../../DATASET.md)*
