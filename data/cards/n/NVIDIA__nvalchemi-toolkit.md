# NVIDIA/nvalchemi-toolkit

⭐ 294 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA/nvalchemi-toolkit) · [官网](https://nvidia.github.io/nvalchemi-toolkit/) · 组织维护

**化学/材料科学 AI 原子模拟的 GPU Python 框架**

NVIDIA 出品的 GPU-first Python 框架，用于 AI 原子模拟：支持批量分子动力学（MD）与几何弛豫、机器学习原子间势（MLIP）的训练/微调/蒸馏，以及模型无关的批量结构生成工作流。内置 NEB 能量景观探索、晶体结构预测原语、多 GPU 域分解与 Zarr 数据存储；可接入 MACE、AIMNet2、UMA 等模型，并通过 agent skill 教导编码助手使用其 API。当前为公开 beta 阶段，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 批量 GPU 模拟：单次模型前向运行多个 MD/弛豫任务，inflight batching
- 支持 MACE、AIMNet2、UMA 及自定义 MLIP 封装（BaseModelMixin）
- LoRA 微调与蒸馏、分布式数据并行训练、可重启 checkpoint
- 多 GPU 域分解与 NEB/伞形采样/元动力学等能量景观工具

## 适用场景

- 在 NVIDIA GPU 上高通量批量运行分子动力学与结构弛豫
- 训练或微调机器学习原子间势（MLIP）模型
- 批量生成候选晶体/分子结构并去重比较
- 通过 NEB 等方法探索反应能量路径

## 场景标签

`微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: NVIDIA ALCHEMI Toolkit is a GPU-first Python framework for AI atomic simulations.
> L11: Run batched molecular dynamics (MD) and relaxation, train or fine-tune
> L131: Create a virtual environment with `uv venv`, then choose an install command

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/nvalchemi-toolkit 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 244 --> 298
    line [248, 249, 252, 255, 256, 257, 259, 260, 264, 276, 286, 289, 291, 293, 294, 294]
```

2026-11-27 248 → 2026-12-26 294（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `19aa68c922cf` · [字段定义](../../DATASET.md)*
