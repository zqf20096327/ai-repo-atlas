# guidogagl/physioex

⭐ 34 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/guidogagl/physioex) · [官网](https://guidogagl.github.io/physioex/) · 组织维护

**面向睡眠研究者的可解释睡眠分期深度学习 Python 库**

基于 PyTorch 的睡眠分期库，提供统一的训练、评估与可解释性工作流：直接读取 17 个公开睡眠数据集的原始记录并按通道惰性预处理缓存；内置 8 种经典分期架构、心肺信号模型与 9 个预训练基础编码器（统一接口，支持加载已发布权重）；提供梯度归因、概念/原型方法与 LRP 等解释手段及守恒诊断；附可视化模块输出信号图、睡眠统计与整夜离线 HTML 浏览页。MIT 许可，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个睡眠数据集按名称直接读取原始记录，预处理惰性缓存
- 8 种经典分期架构与 9 个预训练 EEG/生理信号编码器共享统一接口
- 梯度归因、概念/原型方法与 LRP 解释，附守恒诊断
- 整夜可视化输出为离线可缩放 HTML，可导出 MNE

## 适用场景

- 训练和复现论文中的睡眠分期模型
- 对 EEG/心肺信号分期模型做归因与可解释性分析
- 用预训练编码器提取嵌入并做线性探测
- 整夜记录的可视化审阅与睡眠统计

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: **PhysioEx (Physiological Signal Explainer)** is a Python library for explainable sleep staging with deep learning.
> L28: - **Explainability.** Gradient-based attribution (Saliency, Input×Gradient,
> L110: ```

## 星数曲线

```mermaid
xychart-beta
    title "guidogagl/physioex 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 34]
```

2026-11-11 31 → 2026-12-10 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6337def833f5` · [字段定义](../../DATASET.md)*
