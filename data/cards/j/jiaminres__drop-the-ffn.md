# jiaminres/drop-the-ffn

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/jiaminres/drop-the-ffn) · 个人维护 · 中文 README

**用列注意力替换 FFN 的 107M TinyStories 语言模型及训练工具**

一个 107M 参数的语言模型实验项目：在八个 Transformer 块中去掉静态 FFN，改用列注意力（per-token 列注意力混合 512 通道），基于 TinyStories 数据集训练。仓库提供推理 checkpoint、CPU 离线故事生成脚本、验证集 loss/困惑度评分复现脚本、从零训练与续训脚本、实时 loss 面板与权重导出工具。面向研究本地推理与多卡训练参数量优化的开发者和科研人员，推理可在 CPU 上离线运行，复现评分与训练需 BF16 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 列注意力替代全部 FFN，成本 O(n) 而非 O(n²)
- 提供 62,500 步 checkpoint，可在 CPU 离线生成故事
- 验证 loss 与困惑度评分复现脚本及与官方 TinyStories-2Layers-33M 的对照数据
- 支持从零训练、断点续训、loss 面板与权重导出

## 适用场景

- 在消费级设备上离线生成 TinyStories 风格故事
- 复现验证 loss/困惑度并与官方模型对照
- 从零训练或续训自己的列注意力模型
- 研究 per-token 通道混合机制

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: This 107M-parameter language model replaces the static feed-forward network (FFN) in all eight Transformer blocks wi
> L15: Use Python 3.12. Clone this repository, then download **column-attention-256-step-62500.pt** into the directory con
> L42: Use the weights and Python environment from the quick start. The published scores used a BF16-capable NVIDIA GPU an

## 星数曲线

```mermaid
xychart-beta
    title "jiaminres/drop-the-ffn 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-18", "2026-12-24"]
    y-axis "stars" 10 --> 16
    line [11, 14, 15, 15]
```

2026-12-06 11 → 2026-12-24 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `24fbbd4cf62c` · [字段定义](../../DATASET.md)*
