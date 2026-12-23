# mmschlk/shapiq

⭐ 808 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/mmschlk/shapiq) · [官网](https://shapiq.readthedocs.io) · 组织维护

**机器学习 Shapley 交互值计算库：解释特征协同效应**

Python 包，提供三方面功能：近似任意阶 Shapley 交互值、对机器学习的博弈论算法做基准测试、解释模型预测中的特征交互。扩展 shap 包，面向研究博弈论的科研人员与解释模型的最终用户。提供 Explainer 接口计算 Shapley 值与交互值、网络图可视化、大规模场景的 ProxySPEX 近似器，以及 TabPFNExplainer。要求 Python 3.12 以上，通过 uv 或 pip 安装，部分可选依赖在 Python 3.15 上暂不可用。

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

- 任意阶 Shapley 交互值近似计算（shapiq.approximator/game_theory 模块）
- 兼容 SHAP 用法：设 index='SV' 即得常规 Shapley 值
- 二阶交互网络图可视化（network_plot）
- ProxySPEX 大规模特征近似器与 TabPFN 专用解释器

## 适用场景

- 解释模型预测中特征之间的协同作用
- 为博弈论归因算法做基准测试
- 解释 CLIP/SigLIP 图文匹配中图像块与文本词的交互
- 解释 TabPFN 表格模型的预测

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L18: Shapley Interaction Quantification (`shapiq`) is a Python package for (1) approximating any-order Shapley interacti
> L26: `shapiq` is intended to work with **Python 3.12 and above** and is tested on Python 3.12 to 3.15.
> L46: You can explain your model with `shapiq.explainer` and visualize Shapley interactions with `shapiq.plot`.

## 星数曲线

```mermaid
xychart-beta
    title "mmschlk/shapiq 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 796 --> 809
    line [797, 799, 801, 802, 803, 804, 805, 806, 808, 808]
```

2026-11-24 797 → 2026-12-23 808（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0d17bce7ea53` · [字段定义](../../DATASET.md)*
