# nllerpark/MORPH

⭐ 10 · Python · BSD-3-Clause · 推送 2026-12-19 · [GitHub](https://github.com/nllerpark/MORPH) · 个人维护

**形式化数学双向编译器：Python/TeX/话语与 Lean 4 互译**

独立研究项目，提供从 Python、TeX 与受控数学话语到 Lean 4 证明的确定性正向编译，以及从已验证 Lean 4 声明反向反编译为零 LLM 推理的可读数学阐释（话语/LaTeX/Markdown）。正向管线把目标语言的行政复杂度转为编译器 pass，验证完全交由 Lean 4 kernel；项目自身由本地托管模型在人工指导下开发，并附带 19 个机器检验的 Lean 4 元理论模块（338 个顶层声明）。作者声明为活跃研究软件，非生产就绪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Python/TeX/受控话语 ↔ Lean 4 的双向确定性编译
- 反向编译从 Lean.Environment 提取真实 Lean.Expr，零 LLM 推理
- 19 个 Lean 4 元理论模块、零 sorry/自定义公理
- 无权重更新的小模型（llama3.1:8b 等）数学形式化基准框架

## 适用场景

- 把 Python/TeX 数学表述编译为 Lean 4 可验证证明
- 让不读 Lean 的数学家检视已验证定理的假设、依赖与公理
- 评估未微调的本地小模型配合编译器基础设施后的形式化能力

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: MORPH is an independent mathematical compiler research project: a mathematically
> L61: - **Reverse compilation** extracts actual elaborated `Lean.Expr` types, compiled proof terms, dependencies, and axi
> L31: MORPH is developed by **locally hosted language models** under explicit human

## 星数曲线

```mermaid
xychart-beta
    title "nllerpark/MORPH 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20"]
    y-axis "stars" 5 --> 11
    line [6, 9, 10, 10]
```

2026-12-10 6 → 2026-12-20 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `3d79e0d9bfa2` · [字段定义](../../DATASET.md)*
