# NVIDIA/anchor-bench

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA/anchor-bench) · 组织维护

**机器人执行器系统辨识与神经模型训练工具库**

面向 Newton 物理仿真生态的配置驱动工具包：以 YAML 定义任务，验证后运行对应实现，并在输出目录写入可复现工件。支持轨迹生成、执行器参数辨识（在复制 Newton 世界中回放录制数据）、MPM 沙材拟合与循环执行器模型训练四类任务；提供带版本锁定的 Parquet 数据集加载器、Newton USD 适配器，以及可选的 MLflow 运行追踪。要求 Python 3.10+，使用 uv 管理环境与依赖，另提供 Python API 与贡献者开发工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- YAML 配置驱动任务，输出目录含完成标记可复现重跑
- 四类任务：轨迹生成、执行器/MPM 材料系统辨识、模型训练
- Parquet 数据集加载器与 revision-pinned Hugging Face 数据源
- Newton USD 适配器与可选 MLflow 运行追踪

## 适用场景

- 为机器人执行器拟合参数模型
- 生成执行器指令轨迹用于训练数据准备
- 训练循环神经执行器模型并做验证

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: Anchor Bench is an early-stage, configuration-driven toolkit for robot actuator
> L16: |`actuator_sys_id`|Fit actuator parameters by replaying recorded data in replicated Newton worlds.|
> L18: |`training`|Prepare mapped trajectories and train recurrent actuator models.|

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/anchor-bench 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-24", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e7d81ace144a` · [字段定义](../../DATASET.md)*
