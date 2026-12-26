# tum-pbs/tadpole

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/tum-pbs/tadpole) · [官网](https://tum-pbs.github.io/tadpole/) · 组织维护

**面向科研的 3D PDE 基础模型（自编码器预训练+在线数据生成）**

Tadpole 是一个针对三维偏微分方程的基础模型：以自编码器方式预训练，学习 PDE 解的内在表示；采用 GPU 求解器在线合成训练数据，避免 3D PDE 数据的 IO 与存储瓶颈。预训练后支持多种下游任务：重构（autoencoding）、动力学预测与生成建模，动力学微调使用 LoRA、潜空间变换与跳线连接的参数高效策略。以 pip 从 GitHub 安装，预训练权重发布在 Hugging Face，附教程与 NeurIPS 2026 论文。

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

- 自编码器方式预训练的 3D PDE 基础模型
- GPU 求解器在线合成数据，支持数百 TB 等效规模训练且无存储/IO 开销
- 支持重构、动力学预测、生成建模等多种下游任务
- LoRA+潜空间变换的参数高效微调策略

## 适用场景

- 加载预训练权重对我的 3D 物理场数据做微调与动力学预测
- 在无大规模存储条件下用在线学习框架训练 PDE 代理模型
- 对 PDE 解做生成建模或重构实验

## 场景标签

`科研工具` `微调` · 领域:学习与行业

## 证据(README 行号)

> L27: Tadpole is a foundation model for three-dimensional partial differential equations (PDEs).
> L46: ***Abstract:*** We introduce Tadpole, a novel foundation model for three-dimensional partial differential equations

## 星数曲线

```mermaid
xychart-beta
    title "tum-pbs/tadpole 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-23", "2026-12-26"]
    y-axis "stars" 31 --> 39
    line [32, 34, 35, 36, 37, 38, 38]
```

2026-11-27 32 → 2026-12-26 38（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `58af7bbb0cba` · [字段定义](../../DATASET.md)*
