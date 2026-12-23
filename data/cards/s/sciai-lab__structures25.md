# sciai-lab/structures25

⭐ 28 · Python · LGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/sciai-lab/structures25) · [官网](https://sciai-lab.github.io/structures25/) · 组织维护

**用等变图神经网络的机器学习无轨道DFT 库**

JACS 2025 论文《Stable and Accurate Orbital-Free Density Functional Theory Powered by Machine Learning》的官方代码库：通过等变图神经网络从数据中学习动能泛函，实现无轨道密度泛函理论（OF-DFT）计算。提供 PyPI 安装的推理路径（QM9 与 QMUGS 两个训练模型，输入 xyz 文件），以及基于 uv 的完整研究工作流安装，覆盖数据生成、训练与密度优化流程，并附论文结果复现指南与文档构建方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 等变图神经网络学习动能泛函，实现 OF-DFT 计算
- PyPI 推理路径，提供 QM9 与 QMUGS 两个预训练模型
- uv 安装的完整研究工作流：数据生成、训练、密度优化
- 附带 REPLICATION_GUIDE.md 论文结果复现指南

## 适用场景

- 对 xyz 分子文件运行无轨道 DFT 推理
- 复现论文中的 OF-DFT 计算结果
- 在其上研究动能泛函的机器学习建模

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: This repository contains the code used in our publication Stable and Accurate Orbital-Free Density Functional Theor
> L33: Run inference on xyz files using our model either trained on QM9 (`str25_qm9`) or QMUGS (`str25_qmugs`):
> L36: mldft example.xyz --model str25_qm9

## 星数曲线

```mermaid
xychart-beta
    title "sciai-lab/structures25 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-10", "2026-12-21", "2026-12-23"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-24 25 → 2026-12-23 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b524158ee56a` · [字段定义](../../DATASET.md)*
