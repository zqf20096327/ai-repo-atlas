# tum-pbs/tadpole

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/tum-pbs/tadpole) · [官网](https://tum-pbs.github.io/tadpole/) · 组织维护

**面向科研的 3D PDE 基础模型，支持下游微调**

慕尼黑工业大学团队发布的三维偏微分方程基础模型，预训练方式为自编码器，配合 GPU 在线数据生成框架在不落盘存储的条件下生成训练数据。支持自编码重构、动力学预测、生成建模等多种下游任务，动力学学习提供低秩适应加潜空间变换加跳跃连接的参数高效微调策略。代码通过 pip 从 GitHub 安装，预训练权重发布在 Hugging Face，配套教程、论文、幻灯片与海报。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以自编码器方式预训练的 3D PDE 基础模型
- GPU 在线数据生成，无需 3D PDE 数据的 IO/存储瓶颈
- 支持自编码、动力学预测、生成建模多种下游任务
- 低秩适应等参数高效微调策略

## 适用场景

- 为流体等 3D 物理系统加载预训练权重做微调
- 研究 PDE 基础模型的预训练与下游适配方法
- 运行在线学习框架生成训练数据（教程待补充）

## 场景标签

`科研工具` `微调` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L27: Tadpole is a foundation model for three-dimensional partial differential equations (PDEs).
> L35: (2) Tadpole is pretrained with ***online learning***, utilizing a GPU-based solver to generate diverse data distrib
> L62: pip install git+https://github.com/tum-pbs/tadpole

## 星数曲线

```mermaid
xychart-beta
    title "tum-pbs/tadpole 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-19", "2026-11-20", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-11"]
    y-axis "stars" 28 --> 38
    line [29, 30, 31, 32, 34, 35, 36, 37, 37]
```

2026-11-12 29 → 2026-12-11 37（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8d0af4695bae` · [字段定义](../../DATASET.md)*
