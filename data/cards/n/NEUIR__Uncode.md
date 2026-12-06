# NEUIR/Uncode

⭐ 46 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/NEUIR/Uncode) · [官网](https://passionate11.github.io/Uncode-project-page/) · 组织维护

**为掩码扩散语言模型提供免训练解码校准的研究代码**

ACL 2026 论文的配套代码，实现 UNCODE（又称 PC-Sampler）解码校准方法：通过位置感知加权与频率感知置信度校准，修正掩码扩散模型中基于不确定性采样器的边界偏置与琐细词元偏置，无需微调与架构改动。仓库提供 conda/pip 环境搭建、7 个基准（HumanEval、MBPP、GSM8K、MATH-500、GPQA、Countdown、Sudoku）的评测脚本、多种基线解码方法脚本及解码轨迹热力图绘制，供研究者在固定 checkpoint、提示与解码预算下复现与对比。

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

- 免训练、仅解码端的即插即用校准（位置感知加权 + 校准置信度评分）
- 统一评测脚本覆盖 7 个数学推理、代码生成与问答基准
- 集成 ReMDM、Fast-dLLM、Semi-AR、Margin/Entropy/Confidence 等基线采样策略
- 提供解码轨迹热力图绘制与超参数说明

## 适用场景

- 在 LLaDA/Dream 等掩码扩散模型上复现论文解码校准结果
- 为掩码序研究对比不同 unmasking 顺序策略
- 绘制不同采样器的解码轨迹热力图分析生成顺序

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L24:  A training-free decoding-calibration framework that fixes two systematic biases
> L38: **UNCODE** (**UN**masking **C**alibration for Dec**O**ding **DE**biasing) is a *training-free* decoding-calibration
> L84: UNCODE and all baseline methods can be evaluated across mathematical reasoning, code generation, and question-answe

## 星数曲线

```mermaid
xychart-beta
    title "NEUIR/Uncode 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-06 46 → 2026-12-06 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `ea82a6d63720` · [字段定义](../../DATASET.md)*
