# MolecularAI/REINVENT4

⭐ 930 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/MolecularAI/REINVENT4) · 组织维护

**药物设计研究者：用 RL/TL 生成与优化小分子**

REINVENT 4 是面向小分子设计任务的分子设计工具，覆盖从头设计、骨架跃迁、R 基团替换、连接子设计与分子优化。核心机制为强化学习（RL）：按用户定义的多组分评分性质档案生成优化分子；迁移学习（TL）可创建或预训练生成更接近输入分子集的模型。在 Linux 上开发并完全验证，Windows/macOS 支持有限；Python >=3.11，提供 conda 与 uv（实验性）两种安装路径，安装脚本含 reinvent 命令行入口、评分插件机制与单元/集成测试。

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

- RL 按多组分评分性质档案生成优化分子
- TL 迁移学习生成更接近输入分子集的模型
- 评分插件机制支持自定义评分组件（comp_myscorer）
- 支持 NVIDIA/AMD/Intel ARC/Apple GPU 与 CPU，无 GPU 时自动回退 CPU

## 适用场景

- 针对目标性质档案做小分子从头生成
- 在已有骨架上做骨架跃迁或 R 基团替换
- 通过迁移学习让生成分子贴近已知活性分子集
- 为连接子设计任务生成候选分子

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: molecule design tasks. REINVENT uses a Reinforcement Learning
> L8: (RL) algorithm to generate optimized molecules compliant with a user defined
> L20: REINVENT is being developed on Linux and supports both GPU and CPU. The Linux

## 星数曲线

```mermaid
xychart-beta
    title "MolecularAI/REINVENT4 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 903 --> 932
    line [905, 906, 907, 910, 911, 913, 915, 916, 917, 918, 920, 922, 923, 924, 926, 927, 930]
```

2026-11-17 905 → 2026-12-16 930（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `76557bffaa85` · [字段定义](../../DATASET.md)*
