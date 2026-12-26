# hli1221/imagefusion-nestfuse

⭐ 96 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/hli1221/imagefusion-nestfuse) · 个人维护

**红外与可见光图像融合的 PyTorch 实现（论文代码）**

NestFuse 是 IEEE TIM 2020 论文的官方代码库，实现基于嵌套连接（nest connection）与空间/通道双注意力模型的红外与可见光图像融合网络。自动编码器网络在 MS-COCO 2014 上训练，多尺度深层特征经空间注意力与通道注意力两个阶段处理后融合。仓库附带论文中使用的七个分析评价指标（analysis_metrics_in_paper），并展示融合策略在 RGBT 目标跟踪（以 SiamRPN++ 为基线跟踪器做特征级融合）中的应用。平台要求 Python 3.7、PyTorch >= 0.4.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于嵌套连接与空间/通道注意力的红外-可见光图像融合网络
- 附论文所用七个分析评价指标
- 融合策略扩展应用于 RGBT 目标跟踪（SiamRPN++ 特征级融合）
- 提供论文引用信息与作者联系方式

## 适用场景

- 复现论文中的红外与可见光图像融合结果
- 对融合结果进行论文中使用的指标评估
- 研究图像融合策略在目标跟踪中的应用

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L21: In our fusion strategy, we focus on two types of features: spatial attention model and channel attention model. The
> L1: # NestFuse: An Infrared and Visible Image Fusion Architecture based on Nest Connection and Spatial/Channel Attention
> L9: Python 3.7

## 星数曲线

```mermaid
xychart-beta
    title "hli1221/imagefusion-nestfuse 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 95 --> 97
    line [96, 96]
```

2026-12-23 96 → 2026-12-26 96（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c24c36a1b859` · [字段定义](../../DATASET.md)*
