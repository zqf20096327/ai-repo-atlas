# MolecularAI/REINVENT4

⭐ 942 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/MolecularAI/REINVENT4) · 组织维护

**面向药物化学家的生成式分子设计与优化工具**

REINVENT 4 是一个分子设计工具，支持从头设计、骨架跃迁、R 基团替换、连接子设计与分子优化等小分子设计任务。核心机制为强化学习（RL）：按用户定义的多组分评分性质档案生成优化分子；迁移学习（TL）可创建或预训练模型，使生成分子更接近输入分子集。代码为 Python 3（>=3.11），在 Linux 上开发并完全验证，Windows 支持有限；GPU 非必需但推荐用于迁移学习与训练。通过 git clone 后运行 install.py 安装，另有实验性 uv 安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 强化学习按多组分评分档案生成优化分子
- 迁移学习创建或预训练接近输入分子集的模型
- 支持 CUDA、AMD ROCm、Intel XPU、Apple MPS 与 CPU 后端
- 提供本地采样/评分服务器与 Jupyter notebook 示例

## 适用场景

- 按自定义性质档案从头生成小分子
- 在给定骨架上做骨架跃迁或 R 基团替换
- 通过迁移学习使生成模型贴近已知活性分子
- 用 notebook 演示采样与优化流程

## 场景标签

`强化学习` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: REINVENT is a molecular design tool for de novo design, scaffold hopping,
> L7: molecule design tasks. REINVENT uses a Reinforcement Learning
> L8: (RL) algorithm to generate optimized molecules compliant with a user defined

## 星数曲线

```mermaid
xychart-beta
    title "MolecularAI/REINVENT4 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 911 --> 944
    line [913, 915, 916, 917, 918, 920, 922, 923, 924, 926, 927, 930, 932, 933, 934, 935, 940, 942, 942]
```

2026-11-26 913 → 2026-12-25 942（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `dace3dc210c6` · [字段定义](../../DATASET.md)*
