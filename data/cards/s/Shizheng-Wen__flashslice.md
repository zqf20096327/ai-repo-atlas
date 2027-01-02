# Shizheng-Wen/flashslice

⭐ 11 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/Shizheng-Wen/flashslice) · 个人维护 · 中文 README

**为 Transolver 物理注意力提供融合 Triton 核的 PDE 求解加速库**

论文《Does Transolver really need a Transformer?》的官方配套代码。提供两样东西：以流式两遍扫描计算 slice/deslice 的融合 Triton 内核（不落盘 N×H×G 权重张量、无原子操作、bitwise 确定），以及带论文全部消融开关的 Transolver 模型层。通过 PyPI 或源码安装，需 Python≥3.9、PyTorch≥2.4、Triton≥3.0 与 NVIDIA GPU；按 GPU 类别自动选 tile 表。定位为可嵌入现有代码库的组件，不含训练框架、数据管线或配置系统。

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

- slice/deslice 融合 Triton 内核，bitwise 确定且可复现 eager 结果
- 训练最高 1.35–1.7× 提速、内存节省至 25%，大 slice 数下 4–6.5× 提速
- 论文全部消融变体以单 flag 形式暴露在 Transolver 层上
- 支持 ieee/tf32/bf16 等点积精度模式并设 fp64 parity 门控

## 适用场景

- 在流体力学与工业空气动力学的神经算子训练中替换 Transolver 的 eager 实现
- 在大规模网格点数（百万级以上）下降低显存占用以加深模型
- 在自己的代码库中以组件形式接入 slice/deslice 内核
- 复现或扩展论文中的 Transolver 消融实验

## 场景标签

`推理引擎` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Fused Triton kernels for the slice/deslice coupling of physics-attention,
> L17: from the self-attention among those tokens. This repository provides the two
> L29: It is not a training framework: there is no trainer, data pipeline or config

## 星数曲线

```mermaid
xychart-beta
    title "Shizheng-Wen/flashslice 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-05 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dbc7e9ec16bc` · [字段定义](../../DATASET.md)*
