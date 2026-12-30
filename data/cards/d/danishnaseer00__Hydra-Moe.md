# danishnaseer00/Hydra-Moe

⭐ 3 · Python · 推送 2026-12-19 · [GitHub](https://github.com/danishnaseer00/Hydra-Moe) · 个人维护

**322M 参数 MoE 语言模型的从零训练研究工件**

从零构建的 322M 参数（每 token 约 152M 激活）MoE 语言模型，作者明确声明为研究工件而非产品模型。完整流程覆盖 FineWeb-Edu 3.3B token 预训练、SmolTalk/OpenMathInstruct-2 SFT、三个 GRPO 强化学习阶段（200 步，程序化验证器奖励），并基于 RL 训练集之外的保留提示做量化评估。全部训练与评估运行在 Modal 云基础设施（H100 训练、L4 评估），仓库给出复现入口与成本参考。能力提升限于个位数算术、拒答与能力诚实声明；代码生成与事实可靠性未提升。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个路由专家 + 1 个共享专家、top-2 路由的 decoder-only MoE 架构
- 预训练 → SFT → 三阶段 GRPO 的完整训练管线与检查点
- 基于保留提示与程序化验证器的 held-out 量化评估（seed 2026）
- Modal 云上可复现：评估约 $0.04，最终 RL 阶段约 $0.31

## 适用场景

- 复现一个小规模 MoE 模型的完整训练流程
- 研究 GRPO 阶段对算术/拒答/诚实声明指标的影响
- 作为小模型能力评估方法的参考实现

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L13: Hydra is a **322M-parameter Mixture-of-Experts (MoE) language model** with roughly **152M active parameters per tok
> L22: |**Training**|3.3B-token pretrain → 1-epoch SFT → 3 GRPO stages (200 steps)|

## 星数曲线

```mermaid
xychart-beta
    title "danishnaseer00/Hydra-Moe 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `710b3e090abc` · [字段定义](../../DATASET.md)*
