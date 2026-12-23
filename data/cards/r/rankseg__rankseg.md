# rankseg/rankseg

⭐ 76 · Jupyter Notebook · BSD-3-Clause · 推送 2026-11-23 · [GitHub](https://github.com/rankseg/rankseg) · [官网](https://rankseg.readthedocs.io/) · 组织维护 · 中文 README

**分割模型的后处理库：免重训优化 Dice/IoU 输出**

RankSEG 是一个 Python 后处理库，用度量感知的解码替换分割模型的 argmax 或固定阈值，作用于冻结的 PyTorch 分割模型输出的概率，不重训或微调。支持多类、二类与多标签任务，覆盖自然图像到 3D 医学扫描。提供函数式 API、可选 GPU 加速与省内存筛选选项；提供与 Hugging Face、SAM、MONAI、PaddleSeg 的集成文档与示例。相关研究发表于 JMLR 与 NeurIPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 替换 argmax/阈值的后处理解码，无需重训或微调
- 支持多类、二类、多标签及 3D 医学分割任务
- 提供 PyTorch、Hugging Face、SAM、MONAI、PaddleSeg 集成
- DEP 求解器建模像素间空间依赖（CPU/CUDA）

## 适用场景

- 对已训练好的分割模型直接提升 Dice/IoU 指标
- 3D 医学影像分割的后处理
- 在 SAM、MONAI 等生态中接入即插即用解码

## 场景标签

 · 领域:计算机视觉/图像分割

## 证据(README 行号)

> L20: **RankSEG** replaces `argmax` or fixed thresholds with metric-aware post-processing
> L22: Use it with frozen PyTorch segmentation models for multiclass, binary, and
> L53: preds = RankSEG(metric="dice")(probs)  # replaces argmax; shape: (batch, *spatial)

## 星数曲线

```mermaid
xychart-beta
    title "rankseg/rankseg 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-16", "2026-12-23"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 76]
```

2026-11-24 74 → 2026-12-23 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `754c8fc3280f` · [字段定义](../../DATASET.md)*
