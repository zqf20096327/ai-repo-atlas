# ims-kdks/Learning-to-Parallel-Decoding

⭐ 37 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/ims-kdks/Learning-to-Parallel-Decoding) · [官网](https://ims-kdks.github.io/learning-to-parallel/) · 组织维护 · 中文 README

**扩散大语言模型可学习并行解码加速的研究代码**

ICLR 2026 论文的配套实现：为扩散大语言模型提供可学习的并行解码加速方法，训练一个过滤器来模拟 Extremely Greedy Parallel 策略，在每步解码后选择 token 并决定是否重掩码；另含结束符预测机制，检测到 [EoT] 后丢弃其后 token 以缩减扩散过程的输入规模。提供生成评测、训练数据构建（基于 FLAN 数据集）与过滤器训练脚本，在 GSM8K、MATH、HumanEval、MBPP 上以 TPS、加速比与准确率评估。采用 MIT+NO CLAUDE 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练过滤器模拟 Extremely Greedy Parallel 策略进行 token 选择与重掩码决策
- [EoT] 预测机制动态缩减长输出时的扩散输入规模
- 提供评测脚本 eval_llada.sh 与 generate.py
- training.ipynb 支持用自己的数据集训练过滤器

## 适用场景

- 复现论文中的扩散 LLM 并行解码加速实验
- 在 GSM8K/HumanEval 等基准上评测吞吐与准确率
- 基于自己的数据训练新的解码过滤器模型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L19: Extremely Greedy Parallel strategy: compares the predicted tokens with the reference answer and only remasks the to
> L28: Experiments on **GSM8K**, **MATH**, **HumanEval**, and **MBPP** show that our approach significantly improves throu

## 星数曲线

```mermaid
xychart-beta
    title "ims-kdks/Learning-to-Parallel-Decoding 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-25 37 → 2026-12-24 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8c9b21de720c` · [字段定义](../../DATASET.md)*
