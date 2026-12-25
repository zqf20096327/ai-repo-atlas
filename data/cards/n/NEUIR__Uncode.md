# NEUIR/Uncode

⭐ 46 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/NEUIR/Uncode) · [官网](https://passionate11.github.io/Uncode-project-page/) · 组织维护 · 中文 README

**为掩码扩散 LLM 免训练校准解码偏差的研究代码库**

UNCODE（又称 PC-Sampler）是 ACL 2026 Oral 论文的配套实现：针对 LLaDA、Dream 等掩码扩散语言模型的两类解码偏差（边界位置过早解掩码的 U 形轨迹、高频低信息 token 被过度优先），通过位置感知轨迹加权与参考语料词频校准置信度做免训练校准，不改模型权重与架构。提供 CPU 端 1 秒内校准公式验证 demo（无需下载模型）、8 种解码基线的统一评测脚本（GSM8K、MATH-500、HumanEval 等 7 项基准）与轨迹热图工具，可叠加至 τ-leaping、Fast-dLLM 等并行采样器。全量基准评测需 CUDA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 免训练解码校准：位置感知加权 + 词频校准置信度
- 内置 LLaDA 与 Dream 参考语料，CPU 上 <1s 验证、零 GPU 零模型下载
- 8 种解码基线（Semi-AR、EB-Sampler、Fast-dLLM、ReMDM 等）统一评测脚本
- 可即插即用叠加至并行加速采样器

## 适用场景

- 复现论文中掩码扩散模型的推理与规划基准结果
- 为解掩码顺序研究提供基线对照
- 在不改权重的情况下改进 LLaDA/Dream 的解码质量
- 可视化不同采样器的解码轨迹热图

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L39:  A training-free decoding-calibration framework that fixes two systematic biases
> L100: **UNCODE** (**UN**masking **C**alibration for Dec**O**ding **DE**biasing) is a *training-free* decoding-calibratio
> L113: **Use it as a baseline.** For studies of unmasking order or reasoning in masked diffusion language models, compare

## 星数曲线

```mermaid
xychart-beta
    title "NEUIR/Uncode 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-26 46 → 2026-12-25 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9525da15d382` · [字段定义](../../DATASET.md)*
