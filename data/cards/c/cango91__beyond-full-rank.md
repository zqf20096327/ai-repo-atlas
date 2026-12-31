# cango91/beyond-full-rank

⭐ 4 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/cango91/beyond-full-rank) · 个人维护

**论文配套仓库：JEPA 雅可比体积反演研究的代码与证明**

论文《Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs》的源码仓库，包含实验代码、Lean 4 机器校验证明、确定性 TSV 结果台账、图表脚本与 LaTeX 源码。研究考察联合嵌入模型（LeJEPA 等）中视图不变性如何反转雅可比体积排序。通过 uv 安装依赖并运行测试与实验脚本，可重新生成论文 PDF 图表；支持单次复现合成与视觉实验套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Lean 4 + Mathlib4 机器校验的定理证明
- 以确定性 TSV 台账形式发布全部实验结果
- 可从预计算台账重新生成六幅矢量 PDF 图表
- 覆盖 FashionMNIST/CIFAR-10/ImageNet 等多规模实验

## 适用场景

- 复现或检验论文中的雅可比体积实验结果
- 运行 Lean 4 证明验证理论命题
- 基于其实验脚本扩展 JEPA 相关研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Authors:** Recep Kerem Çelik\* and Can Göloğlu\* (\*Equal contribution) — **Preprint PDF (`paper/main.pdf`)**
> L5: Code, machine-checked Lean 4 proofs, deterministic TSV ledgers, figure scripts, and LaTeX sources for **Beyond Full 

## 星数曲线

```mermaid
xychart-beta
    title "cango91/beyond-full-rank 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bfe89867f77f` · [字段定义](../../DATASET.md)*
