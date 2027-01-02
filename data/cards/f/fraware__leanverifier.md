# fraware/leanverifier

⭐ 88 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/fraware/leanverifier) · 个人维护

**用 Lean 4 对仿射二分类器做精确性质验证的研究工具**

LeanVerifier 是一个研究性技术预览项目，使用 Lean 4 对有理数域上的仿射二分类器进行精确形式化检查，验证在 L∞ 半径范围内分类标签是否保持不变，并输出 verified/refuted 等退出码，refutation 附带具体的标签翻转输入。支持重新训练并重放 Iris 十个分类器及 16/64 特征数字分类器。依赖 Lean 4（v4.32.1，经 elan）与 Python 3.11+；明确不覆盖神经网络、transformer 等模型，v0.1.0 尚未授权发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Lean 4 定理证明仿射二分类器的分数端点可达性
- 精确模式输出 verified (0) / refuted (9) 及理由码退出码表（0-8）
- refutation 包含有理数标签翻转输入，JSON 保存计算记录
- CLI 含 validate-model/verify/inspect 与公理审计脚本

## 适用场景

- 验证小规模线性分类器在输入扰动下的标签稳定性
- 复现并核查已记录的 Iris 分类器验证结果
- 作为形式化方法与 ML 可验证性结合的研究基础

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: **LeanVerifier** is a research technical preview for *exact* formal checks of affine binary classifiers over the rat
> L36: The Lean theorem proves both score endpoints are attained. Write s for the reference score and d for the radius tim
> L48: Given a dimensionally valid affine binary classifier over exact rationals ℚ, a reference input \(x\), and a nonnega

## 星数曲线

```mermaid
xychart-beta
    title "fraware/leanverifier 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 87 --> 89
    line [88, 88]
```

2026-12-03 88 → 2027-01-02 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `824ec3214dba` · [字段定义](../../DATASET.md)*
