# nrdxp/grounding-necessity

⭐ 74 · Lean · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/nrdxp/grounding-necessity) · 个人维护

**用 Lean 4 机器检验的闭式计算信息界与可废弃对齐条件定理集**

形式化研究仓库：用 Lean 4（mathlib）机器检验闭式计算（任意架构的学习系统）不能在训练/提示输入 Y 之外凭空产生关于未观测状态 X 的互信息，任何经验增益必须由外部接地通道 E 支付，并给出 KL-DPI、Fano 下界、多轮动作-观测有向信息界等 36 个核心定理。分两层：Grounding/ 与 Audit.lean 为形式层（339 个声明、零 sorry、零自定义公理），docs/paper.qmd 渲染为面向公众的白皮书 PDF/HTML。通过 nix-shell + lake build 验证，Apache 2.0 许可。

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

- 36 个头条定理全部经 Lean 4 机器检验，零 sorry、零自定义公理
- Audit.lean 自动扫描全部 339 个声明的外来公理与内核信任逃逸
- 覆盖 MI-DPI、Fano 误差下界、n 轮自适应动作-观测信息界
- 形式层与白皮书严格分层，附录 A 将每个数学主张链接到对应 Lean 声明

## 适用场景

- 研究 AI 对齐中接地必要性的形式化基础
- 以机器检验的信息论界论证闭式计算的经验增益上限
- 复现或扩展该 Lean 4 形式化并运行公理审计

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Information bounds on closed computation and the conditions for defeasible alignment—machine-checked in Lean 4.**
> L38: All definitions live over `[Fintype α]` and `ℝ` (no `MeasureTheory`, no `Convex`, no `ENNReal`), verified in Lean `
> L57: 2. **Exposition layer (docs/paper.qmd → grounding-necessity.pdf):** translates the checked theorems into plain Engl

## 星数曲线

```mermaid
xychart-beta
    title "nrdxp/grounding-necessity 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 49 --> 76
    line [51, 70, 72, 74]
```

2026-12-26 51 → 2026-12-30 74（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `899f1d3a9bce` · [字段定义](../../DATASET.md)*
