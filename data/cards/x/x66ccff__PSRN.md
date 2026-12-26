# x66ccff/PSRN

⭐ 28 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/x66ccff/PSRN) · 组织维护 · 中文 README

**面向科研人员的 GPU 并行符号回归库，从数据中发现符号表达式**

PSE（并行符号枚举）的官方 PyTorch 实现，核心为 PSRN（并行符号回归网络）模块：在 GPU 上同时评估数百万条符号表达式并进行自动子树复用，用于从 CSV 数据中发现物理规律的符号表达式。提供 pip 安装与 psrn-run CLI，支持自定义算子库、表达式探针（命中即停）、输入槽数与层数调整以控制显存占用。论文入选 Nature Computational Science 2026 年 1 月封面文章。许可证为 MIT + NO CLAUDE（MITNC-1.0）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 上并行评估数百万条符号表达式并自动复用子树
- psrn-run CLI 支持自定义 CSV 数据、算子库与表达式探针
- 可通过降低层数/使用 semi_koza 或 basic 算子集减少显存占用
- 支持源码 clone 后 editable 模式安装修改

## 适用场景

- 从实验 CSV 数据中发现变量间的符号表达式/物理定律
- 在给定算子库约束下做符号回归拟合
- 用表达式探针验证数据是否符合已知公式

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: This repository contains the official PyTorch implementation of PSE (Parallel Symbolic Enumeration): A fast and eff
> L34: pip install psrn
> L72: > - The experiments were performed on servers with Nvidia A100 (80GB) and Intel(R) Xeon(R) Platinum 8380 CPUs @ 2.3

## 星数曲线

```mermaid
xychart-beta
    title "x66ccff/PSRN 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-23", "2026-12-26"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-27 27 → 2026-12-26 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `57a00add7344` · [字段定义](../../DATASET.md)*
