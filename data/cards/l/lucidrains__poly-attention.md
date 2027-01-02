# lucidrains/poly-attention

⭐ 55 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lucidrains/poly-attention) · 个人维护

**面向深度学习研究者的高阶自注意力机制 PyTorch 实现**

将 Chakrabarti 等人（Columbia）提出的 Poly-attention 高阶自注意力方案实现为 PyTorch 模块，提供标准形式、线性（kernel）变体及任意阶线性形式，并附一个基于该注意力构建的 Vision Transformer（PolyViT）。面向研究人员与开发者，pip 安装后可在自定义模型中调用；README 含 function composition 任务的演示脚本与快速测试命令，并附多篇相关论文引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PolyAttention 高阶自注意力模块的 PyTorch 实现
- LinearPolyAttention / LinearNPolyAttention 线性与任意阶变体
- 基于 Poly-Attention 的 Vision Transformer（PolyViT）
- n-order 注意力的 key value 缓存与 GQA 缓存优化

## 适用场景

- 在自己的 Transformer 模型中替换/试验高阶自注意力机制
- 复现论文中 function composition 任务的训练演示
- 基于 PolyViT 搭建视觉模型进行实验

## 场景标签

 · 领域:深度学习/模型组件

## 证据(README 行号)

> L3: Implementation of Poly-Attention, a general scheme for higher-order self-attention
> L14: import torch

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/poly-attention 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-12-04 55 → 2027-01-02 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9463ae18a669` · [字段定义](../../DATASET.md)*
