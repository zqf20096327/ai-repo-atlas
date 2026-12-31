# lucidrains/x-mlps-pytorch

⭐ 51 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lucidrains/x-mlps-pytorch) · 个人维护

**为开发者提供 PyTorch MLP 及其变体的实现集合**

收录多种 MLP 及其变体实现的 PyTorch 库，目的是避免在不同项目（尤其是强化学习）中重复实现。以 Python 包形式通过 pip 安装，导入即可使用 MLP 模块。README 未逐一列出已实现的变体清单，但在引文部分给出十余篇论文的 BibTeX（覆盖 Primer、ReLU² 激活函数、nGPT、超球面归一化 RL、CoordConv、RevIN 时序预测、连续学习稀疏微调等方向），提示实现来源。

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

- pip 安装的 PyTorch 库，导入 MLP 即可用
- 收录多种 MLP 变体实现，避免跨项目重复实现
- 提供十余篇论文的 BibTeX 引文（RL、激活函数、归一化等方向）

## 适用场景

- 强化学习项目中直接复用 MLP 及变体实现
- 不同深度学习项目间统一 MLP 组件避免重写
- 按论文引文查找对应架构实现的出处

## 场景标签

 · 领域:深度学习/模型实现库

## 证据(README 行号)

> L3: Just a repository that will house MLPs for Pytorch, from garden variety to the exotic, so as to avoid having to reim
> L8: $ pip install x-mlps-pytorch

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/x-mlps-pytorch 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-30", "2026-12-31"]
    y-axis "stars" 49 --> 52
    line [51, 50, 51, 51]
```

2026-12-02 51 → 2026-12-31 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1a712f432dba` · [字段定义](../../DATASET.md)*
