# model-architectures/GRAPE

⭐ 122 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/model-architectures/GRAPE) · [官网](https://model-architectures.github.io/GRAPE/) · 组织维护

**面向 LLM 研究者的群论位置编码框架与训练代码（ICLR 2026）**

ICLR 2026 论文 GRAPE 的配套代码库：以群作用统一乘性（RoPE）与加性（ALiBi、FoX）两类位置编码机制，给出 SO(d) 旋转与 GL(d+k) 幂幺提升的数学构造及 Rodrigues 型快速公式。代码提供基于 Fineweb-Edu-100B 与 OpenWebText 的数据准备、torchrun 多卡分布式预训练脚本、数据顺序可复现控制，并集成 lm-evaluation-harness 在 7 个任务上评测。面向复现论文实验与研究者，要求 8×80G 显存的 A100/H100 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一乘性与加性位置编码的群论框架，精确恢复 RoPE/ALiBi/FoX
- Rodrigues 型闭式公式实现 O(d) 快速应用
- 支持多卡分布式预训练与数据顺序/bitwise 级可复现配置
- 集成 lm-evaluation-harness 标准评测（ARC-E 等 7 任务）

## 适用场景

- 复现论文中 GRAPE 的预训练与评测实验
- 在自有数据上训练采用 GRAPE 位置编码的 Transformer
- 对比 RoPE/ALiBi/FoX/GRAPE 的基准表现

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: ICLR 2026
> L9: **[ICLR 2026]** **GRAPE: Group Representational Position Encoding**
> L11: GRAPE is a unified group-theoretic framework for positional encoding that subsumes multiplicative mechanisms (like 

## 星数曲线

```mermaid
xychart-beta
    title "model-architectures/GRAPE 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 121 --> 123
    line [122, 122]
```

2026-11-27 122 → 2026-12-26 122（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `356c76e9b521` · [字段定义](../../DATASET.md)*
