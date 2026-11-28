# NVIDIA/cosmos-data-factory

⭐ 96 · NOASSERTION · 推送 2026-10-30 · [GitHub](https://github.com/NVIDIA/cosmos-data-factory) · 组织维护

**面向 Physical AI 的合成数据生成工作流蓝图与技能集**

NVIDIA 推出的 Cosmos Data Factory（CDF），由 agent 驱动的蓝图与可组合技能构成，把真实数据转化为带标注的训练数据集，覆盖整理、富化、标注、增强与生成环节，可在自有 GPU 或云端 GPU 上运行。提供 5 个参考蓝图（自动驾驶数据集生成、缺陷图像生成、事件视频生成、图像属性增强、视频数据增强）与 6 个核心技能（AnomalyGen、增强、自动标注、检索、编排、仿真）。蓝图以 Airflow DAG 形式运行于 CDF Orchestration，各蓝图支持 Kubernetes，部分支持 OSMO 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个参考蓝图覆盖自动驾驶、缺陷检测、事件视频等场景
- 6 个核心技能可单独使用或组合为自定义 DAG
- 通过 Cosmos Evaluator 校验合成视频的物理准确性与对象一致性
- 提供 LoRA 微调配方适配自有数据的生成与质检模型

## 适用场景

- 为自动驾驶特定场景扩充更多驾驶片段样本
- 在真实缺陷样本不足时生成模拟缺陷图像训练检测模型
- 把已有监控/行车视频转换为不同天气光照下的增强数据集

## 场景标签

`工作流自动化` `图像生成` `视频生成` `微调` · 领域:效率与自动化

## 证据(README 行号)

> L3: NVIDIA Cosmos Data Factory (CDF) is a set of agent-driven blueprints and composable skills that turn real data into 
> L9: |**Autonomous Vehicle Dataset Generation**|Finds driving clips similar to an example video with Cosmos Curator and C
> L15: All reference blueprints run as Airflow DAGs through CDF Orchestration. Kubernetes is supported for every blueprint

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cosmos-data-factory 星数(近 20 点)"
    x-axis ["2026-10-25", "2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28"]
    y-axis "stars" 47 --> 100
    line [51, 53, 60, 63, 65, 67, 69, 70, 51, 76, 77, 79, 80, 81, 82, 85, 94, 95, 96, 96]
```

2026-10-25 51 → 2026-11-28 96（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f9487e7f74f5` · [字段定义](../../DATASET.md)*
