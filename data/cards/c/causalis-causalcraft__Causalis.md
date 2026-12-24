# causalis-causalcraft/Causalis

⭐ 45 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/causalis-causalcraft/Causalis) · [官网](https://causalis.causalcraft.com/) · 个人维护

**面向实验与观察数据的 Python 因果推断库**

Causalis 是一个 Python 因果推断库，按研究场景（经典 RCT、CUPED、Unconfoundedness、GATE、合成控制、DID、IV、Uplift/CATE 等）组织工作流，统一 fit() → estimate() 接口。提供 Pydantic 数据契约、稳健性检验，以及内置的 DGP 数据生成器（含异质处理效应、潜在变量与相关混杂变量）。通过 pip 安装，配套文档站点与基于真实案例的 notebook。维护者为 Ioann Martynov。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按场景组织的因果推断工作流，统一 fit() → estimate() 接口
- 覆盖 RCT、CUPED、DML IRM、合成控制、DID、IV、CATE 等估计器
- Pydantic 数据契约与稳健性检验
- 内置 DGP 数据生成器，支持连续/二值/Poisson/gamma 结局

## 适用场景

- 分析 A/B 实验并进行 CUPED 方差缩减
- 对观察数据做 DML 处理效应估计
- 估计子群平均处理效应（GATE）
- 生成含真实效应的模拟实验数据用于方法验证

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L11: Robust causal inference for experiments and observational studies in Python, organized around **scenarios** (e.g., 
> L18: - Scenario-first workflows (you pick the study design; Causalis provides best-practice defaults).
> L109: |Unconfoundedness|DML IRM|Unconfoundedness, Overlap, SUTVA, No leakage, Score stability|

## 星数曲线

```mermaid
xychart-beta
    title "causalis-causalcraft/Causalis 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-20", "2026-12-24"]
    y-axis "stars" 22 --> 47
    line [24, 34, 45, 45]
```

2026-11-25 24 → 2026-12-24 45（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eb7a9bc78c7a` · [字段定义](../../DATASET.md)*
