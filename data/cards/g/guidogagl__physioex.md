# guidogagl/physioex

⭐ 34 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/guidogagl/physioex) · [官网](https://guidogagl.github.io/physioex/) · 个人维护

**睡眠分期可解释深度学习研究库：训练、评估与归因**

PyTorch 编写的 Python 库，提供睡眠分期模型的标准训练与评估流程：19 个睡眠数据集直接从原始记录读取并懒式预处理缓存；经典分期架构、心肺信号模型与预训练基础编码器共享统一接口，可通过 load_from_pretrained 加载已发布权重；提供梯度归因、概念/原型方法与 LRP 等可解释性工具及守恒诊断；附信号、睡眠图与归因的可视化（含离线 HTML 夜间浏览器）与 MNE 导出。命令行支持 train/finetune/test_model。面向睡眠研究科研人员。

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

- 19 个睡眠数据集按名解析，直接读取原始记录并磁盘缓存预处理
- 梯度归因（含 DFT/STFT 变体）、概念/原型方法与 LRP，附守恒诊断
- 经典架构、心肺模型与 9 个预训练编码器统一接口，预训练权重可加载
- PyTorch 训练评估循环与 CLI（train/finetune/test_model）

## 适用场景

- 复现与训练文献中的睡眠分期模型
- 对分期模型做梯度归因与概念级解释
- 加载预训练编码器做 EEG 嵌入提取与线性探针
- 将整夜预测导出为可缩放的离线 HTML 浏览

## 场景标签

`科研工具` `模型训练` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **PhysioEx (Physiological Signal Explainer)** is a Python library for explainable sleep staging with deep learning.
> L15: PhysioEx provides a standard, reproducible way to train and evaluate
> L28: - **Explainability.** Gradient-based attribution (Saliency, Input×Gradient,

## 星数曲线

```mermaid
xychart-beta
    title "guidogagl/physioex 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-21"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 34]
```

2026-11-22 31 → 2026-12-21 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1dbf8653af59` · [字段定义](../../DATASET.md)*
