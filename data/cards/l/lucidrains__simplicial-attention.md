# lucidrains/simplicial-attention

⭐ 49 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lucidrains/simplicial-attention) · 个人维护

**2-simplicial 注意力机制的 PyTorch 实现库**

以 PyTorch/Triton 实现 Clift et al. (2019) 提出、Roy et al. (2025)《Fast and Simplex》实用化的 2-simplicial 注意力，提供 SlidingWindowTwoSimplicialMHA 模块，支持基于行列式的 SO(3) 旋转位置编码，附 Enwik8 字符级语言建模训练示例。面向研究者与深度学习开发者，通过 pip 安装，代码含引用的两篇论文及 Transformer 架构局限性论文的 BibTeX。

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

- 提供 SlidingWindowTwoSimplicialMHA 滑窗二阶单纯形注意力模块
- 支持基于行列式的 SO(3) rotary embeddings
- 附 Enwik8 每 2 层应用的训练示例脚本
- README 给出三篇相关论文的 BibTeX 引用

## 适用场景

- 在语言模型训练中尝试 2-simplicial 注意力机制
- 复现 Fast and Simplex 论文的实验
- 在现有 Transformer 结构中替换标准多头注意力

## 场景标签

 · 领域:深度学习/模型实现

## 证据(README 行号)

> L5: Implementation of 2-simplicial attention proposed by Clift et al. (2019) and the recent attempt to make practical in
> L23: from simplicial_attention import SlidingWindowTwoSimplicialMHA

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/simplicial-attention 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-12-30 49 → 2027-01-01 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `034807942566` · [字段定义](../../DATASET.md)*
