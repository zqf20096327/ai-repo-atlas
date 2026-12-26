# Li-Jinsong/DAEDAL

⭐ 175 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Li-Jinsong/DAEDAL) · 组织维护

**为扩散大语言模型提供免训练变长去重策略的论文代码库**

ICLR 2026 论文 DAEDAL 的官方实现：面向扩散大语言模型（DLLM）的两阶段推理策略，解除静态预定义生成长度限制。第一阶段在去噪前依据序列末端 EOS 置信度迭代扩展初始长度；第二阶段在去噪过程中对高不确定性的 [MASK] 位置插入新掩码块实现动态区域扩展。策略免训练，提供基于 LLaDA-8B-Instruct 与 LLaDA-1.5 检查点的评测脚本，代码基于 LLaDA 与 lm-evaluation-harness 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段机制：初始长度调整（EOS 置信度驱动）+ 迭代掩码插入
- 免训练推理策略，无需修改模型权重
- 提供 LLaDA-8B-Instruct 与 LLaDA-1.5 检查点的评测脚本
- 附推理过程可视化展示

## 适用场景

- 复现论文中 DLLM 变长生成实验
- 为扩散语言模型评测变长去重策略效果
- 研究 DLLM 与自回归模型的生成效率对比

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18:  💡 DAEDAL is a `training-free` denoising strategy that unlocks dynamic and variable-length generation for DLLMs, ac
> L37: We introduce DAEDAL, a training-free, two-phase inference strategy designed to listen to these internal signals and
> L61: ## 🔧 Setup

## 星数曲线

```mermaid
xychart-beta
    title "Li-Jinsong/DAEDAL 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-12", "2026-12-24", "2026-12-26"]
    y-axis "stars" 173 --> 177
    line [176, 175, 174, 175, 175]
```

2026-11-27 176 → 2026-12-26 175（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `54ec164e81f8` · [字段定义](../../DATASET.md)*
