# NEUIR/Uncode

⭐ 46 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/NEUIR/Uncode) · [官网](https://passionate11.github.io/Uncode-project-page/) · 组织维护 · 中文 README

**为掩码扩散 LLM 提供免训练解码偏差校准的研究代码**

UNCODE（曾名 PC-Sampler）是掩码扩散语言模型（LLaDA、Dream）的免训练解码校准方法与配套评测代码：针对不确定性采样器的刚性边界偏差与平凡词偏差，采用位置感知轨迹加权与参考语料词频校准置信度，不改动模型权重与架构。提供 MATH-500、HumanEval、GSM8K 等 7 项基准的评测脚本、基线解码方法对比与解码轨迹热力图生成，需在 CUDA GPU 上运行 LLaDA-8B 级模型。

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

- 免训练、即插即用的解码侧校准，不改模型权重
- 提供 8 种基线解码方法的统一评测脚本
- 可叠加至 τ-leaping、EB-Sampler、Fast-dLLM 等并行采样器
- 生成解码轨迹热力图可视化

## 适用场景

- 作为掩码扩散模型解掩码顺序研究的基线方法
- 在固定 checkpoint 与提示下对比不同解码策略的推理精度
- 复现论文中 GSM8K、MATH-500 等基准的评测结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L30:  A training-free decoding-calibration framework that fixes two systematic biases
> L52: **UNCODE** (**UN**masking **C**alibration for Dec**O**ding **DE**biasing) is a *training-free* decoding-calibration
> L98: UNCODE and all baseline methods can be evaluated across mathematical reasoning, code generation, and question-answe

## 星数曲线

```mermaid
xychart-beta
    title "NEUIR/Uncode 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-20 46 → 2026-12-19 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5a92b3885ef7` · [字段定义](../../DATASET.md)*
