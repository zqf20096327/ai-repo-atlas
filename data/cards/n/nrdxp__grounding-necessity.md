# nrdxp/grounding-necessity

⭐ 79 · Lean · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/nrdxp/grounding-necessity) · 个人维护

**面向 AI 安全研究者的信息论边界 Lean 4 机器检验论文库**

包含两篇伴随论文及其独立的 Lean 4 形式化库：第一篇《Grounding Necessity》建立

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 个主定理、349 个声明的机器检验库（零 sorry、零自定义公理）
- 伴随论文提供合成 PyTorch 实验验证可证伪预测
- 定义限定于有限类型上的信息论，不依赖测度论
- 包含审计门控的 Audit 模块对声明进行核验

## 适用场景

- 研究闭式计算与外部信息通道的信息论边界
- 为 AI 对齐治理论证寻找可机器检验的形式化基础
- 查阅基于数据处理不等式的可证伪模型预测

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: This repository contains two companion papers and their independent, audit-gated Lean 4 libraries (built on one shar
> L18: This repository grew out of intuitions about alignment and "AI" systems that kept surfacing during my work on facto
> L67: All definitions live over `[Fintype α]` and `ℝ` (no `MeasureTheory`, no `Convex`, no `ENNReal`), verified in Lean `

## 星数曲线

```mermaid
xychart-beta
    title "nrdxp/grounding-necessity 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 49 --> 81
    line [51, 70, 72, 74, 79]
```

2026-12-26 51 → 2026-12-31 79（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a447d8071b9f` · [字段定义](../../DATASET.md)*
