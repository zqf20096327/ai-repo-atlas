# nrdxp/grounding-necessity

⭐ 83 · Lean · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/nrdxp/grounding-necessity) · 个人维护

**面向 AI 安全研究者的信息论对齐形式化论文与 Lean 4 证明库**

仓库收录两篇伴随论文及其 Lean 4 机器验证库：《Grounding Necessity》建立封闭计算对未观测现实新增信息为零、外部通道增益至多 +b 位的加性守恒界；《Routing Compression》在有限容量瓶颈下建立乘性路由杠杆定律，并附 PyTorch 合成实验验证。定义全部基于有限类型，无测度论依赖，零 sorry、零自定义公理，面向 AI 对齐与形式化验证研究者。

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

- 39+32 个头条定理、546 个经审计声明，Lean 4 机器验证
- 零 sorry、零自定义公信，仅依赖标准公理
- 覆盖守恒界的完整证明与可复现 PyTorch 验证实验
- 全部定义限定在有限类型上，无测度论/ENNReal 依赖

## 适用场景

- 研究封闭计算与外部接地通道的信息论界限
- 在对齐论证中引用机器验证的形式化结果
- 复现或扩展有限信息论的 Lean 4 形式化

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: This repository contains two companion papers and their independent, audit-gated Lean 4 libraries (built on one shar
> L11: 1. **Paper 1 — *Grounding Necessity*:** **grounding-necessity.pdf** (Quarto source: docs/paper.qmd; Lean 4: `Ground
> L18: This repository grew out of intuitions about alignment and "AI" systems that kept surfacing during my work on facto

## 星数曲线

```mermaid
xychart-beta
    title "nrdxp/grounding-necessity 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 48 --> 84
    line [51, 70, 72, 74, 79, 81, 81]
```

2026-12-26 51 → 2027-01-02 81（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e84c69573186` · [字段定义](../../DATASET.md)*
