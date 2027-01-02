# nrdxp/grounding-necessity

⭐ 83 · Lean · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/nrdxp/grounding-necessity) · 个人维护

**面向 AI 安全研究者的信息论形式化论文与 Lean 4 证明库**

包含三篇论文及独立的 Lean 4 形式化库（共享基础：124 条已审计定理、904 个声明），研究封闭计算的信息守恒界：Paper 1 建立封闭计算对不可观测现实新增经验比特为零的加性界；Paper 2 建立有限瓶颈下路由先于压缩的乘性杠杆；Paper 3 建立评判者聚合的委托界与可废止对齐条件。Paper 2、3 附多种子 PyTorch CPU 验证实验，含 Quarto/LaTeX 源码与共享参考文献。作者说明项目源自其对 factoring-trust 相关工作的直觉。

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

- 三篇论文 + Lean 4 机器检验库（124 审计定理/904 声明）
- Paper 2、3 附多种子 PyTorch CPU 可复现验证
- 以 nats 表述的信息界与显式适用范围限定

## 适用场景

- 研究 AI 对齐/可验证性的信息论基础
- 复用或扩展 Lean 4/Maven Mathlib 形式化证明
- 复现 Paper 2、3 的 PyTorch 数值验证

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: This repository contains a three-paper series and its independent, audit-gated Lean 4 libraries (built on one shared
> L19: This repository grew out of intuitions about alignment and "AI" systems that kept surfacing during my work on facto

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ff188b7cb645` · [字段定义](../../DATASET.md)*
