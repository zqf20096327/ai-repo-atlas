# tjamescouch/bigbabytalk

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/tjamescouch/bigbabytalk) · [官网](https://tjamescouch.github.io/bigbabytalk/) · 个人维护

**用纯 Selection Calculus 编写的放大版 transformer 语言模型实验项目**

将 babytalk 的单层字符级语言模型放大：模型完整定义以一页 sel（Selection Calculus）的 argmin 程序表达，由 sel2metal 编译为 Apple Silicon Metal 与 NVIDIA CUDA 计算内核，无需编写设备、autograd 或内核代码。在 2.23 GB TinyStories 语料及 CC0 戏剧、OASST2 对话语料上训练字符与 BPE 模型，规模从 34K 到 84M 参数；results/ 目录包含分词器对比、规模化阶梯、GRPO、多智能体信号博弈等实验记录，并提供 NumPy float64 独立前向校验与逐字重叠检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型定义为一页 sel 语言程序，编译到 Metal 与 CUDA 内核
- char 与 BPE 模型在同一 nats/char 单位下评估，含字符级上界计算
- NumPy float64 独立前向校验（偏差 < 3e-7 nats/char）与 LZ77 逐字重叠检查
- results/ 覆盖规模化阶梯、GRPO、Dream 蒸馏、涌现通信等实验

## 适用场景

- 在 TinyStories 规模阶梯上复现语言模型缩放实验
- 研究以声明式 sel 程序替代手写内核的模型实现方式
- 对比字符级与 BPE 子词模型的归一化损失

## 场景标签

`强化学习` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: per character (single run). `bigbabytalk` asks how far that same idea goes: a
> L8: Apple Silicon Metal and NVIDIA CUDA compute kernels by

## 星数曲线

```mermaid
xychart-beta
    title "tjamescouch/bigbabytalk 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `240c4e0b2bdb` · [字段定义](../../DATASET.md)*
