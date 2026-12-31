# SII-ljh/MANTA

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/SII-ljh/MANTA) · 组织维护 · 中文 README

**MANTA 上下文压缩方法官方代码：ICLR 2027 论文实现**

MANTA（MAtryoshka Nesting with Tolerance-conditioned Allocation）的官方代码发布，提出信息自适应上下文压缩方法：将上下文块编码为嵌套、重要性排序的 Matryoshka token，任意前缀构成有效压缩表示；Elastic Allocator 依据全局容差直接从内容预测各块的最小分配量，使压缩比成为单一模型内的连续推理时控制项。README 给出 MRQA 上的 token-F1 结果表、conda/pip 环境安装步骤与 BibTeX 引用，要求 Python 3.10+ 与 PyTorch 2.2+，Apache-2.0 许可。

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

- Matryoshka token 嵌套编码，任意前缀为有效压缩表示
- Elastic Allocator 按内容预测分配，无需重训即可调整压缩比
- 单一 checkpoint 覆盖多压缩比（65×/134× 示例）
- 提供 MRQA 基准结果表与复现环境脚本

## 适用场景

- 复现 ICLR 2027 论文的上下文压缩实验
- 在 MRQA 类任务上比较不同压缩比的表现
- 研究长上下文 KV cache 压缩方法时参考实现

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L24: **MANTA** (**MA**tryoshka **N**esting with **T**olerance-conditioned **A**llocation) introduces *information-adapti
> L26: - **Matryoshka Tokens** — Encode each context chunk into nested, importance-ordered Matryoshka tokens, where any pr
> L44: ## Quick Start

## 星数曲线

```mermaid
xychart-beta
    title "SII-ljh/MANTA 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 16
    line [4, 10, 12, 13, 14, 15, 15]
```

2026-12-21 4 → 2026-12-31 15（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `935d50e1acfe` · [字段定义](../../DATASET.md)*
