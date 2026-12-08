# tum-pbs/tadpole

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/tum-pbs/tadpole) · [官网](https://tum-pbs.github.io/tadpole/) · 组织维护

**面向科研用户的 3D PDE 基础模型 Tadpole**

Tadpole 是三维偏微分方程（PDE）的基础模型，以自编码器方式预训练，并通过 GPU 求解器的在线数据生成框架合成训练数据，避免 3D PDE 数据的存储与 I/O 瓶颈。支持自编码、动力学预测、生成建模等多种下游任务，动力学任务采用 LoRA、潜空间变换与 skip 连接的参数高效微调策略。提供 pip 安装、Hugging Face 预训练权重与教程，面向科研人员进行 PDE 学习与物理仿真研究。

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

- 以自编码器预训练学习 PDE 解的表示
- GPU 在线数据生成，无需 3D 数据存储与 IO
- 支持自编码、动力学预测、生成建模等下游任务
- 参数高效微调策略（LoRA+潜空间变换+skip 连接）

## 适用场景

- 加载预训练权重对 3D PDE 任务做微调
- 构建 PDE 代理模型用于物理仿真研究
- 运行在线学习框架生成训练数据

## 场景标签

`微调` `模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: Tadpole is a foundation model for three-dimensional partial differential equations (PDEs).
> L34: (3) Tadpole is able to process ***multiple downstream tasks***, including autoencoding, dynamics prediction, and ge

## 星数曲线

```mermaid
xychart-beta
    title "tum-pbs/tadpole 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-19", "2026-11-20", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-08"]
    y-axis "stars" 28 --> 37
    line [29, 30, 31, 32, 34, 35, 36, 36]
```

2026-11-08 29 → 2026-12-08 36（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `971abb34e905` · [字段定义](../../DATASET.md)*
