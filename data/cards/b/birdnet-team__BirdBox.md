# birdnet-team/BirdBox

⭐ 52 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/birdnet-team/BirdBox) · [官网](https://birdnet-team.github.io/BirdBox/) · 组织维护

**研究者用深度学习检测音频录音中鸟类的鸣叫**

BirdBox 提供在音频录音中检测与评估鸟鸣的深度学习系统：将频谱图图像输入实时检测 transformer（DEIM-D-FINE），在时间与频率维度识别并定位鸟的发声。模型 Just-Bird-N 体积小，可在桌面与浏览器 demo 中运行。通过 pip 安装，提供 CLI 命令 birdbox-detect，模型首次使用时下载并按 release 附带的 SHA256SUMS.txt 校验；代码 MIT、模型权重 Apache-2.0。项目仍在开发中，性能可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 目标检测模型在频谱图上识别并定位鸟鸣（时间+频率）
- 提供 CLI 命令与 ONNX 格式模型导出
- 浏览器 demo 本地运行模型，无需安装与上传
- 模型下载附带 SHA256SUMS.txt 校验

## 适用场景

- 对野外录音进行鸟类鸣叫检测
- 开展生物声学分析与科研并引用本工具
- 浏览器中直接试听并标注检测结果导出

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L9: BirdBox is a comprehensive system for detecting and evaluating bird calls in audio recordings using deep learning. I
> L4:  Deep Learning Bird Call Detection & Evaluation System

## 星数曲线

```mermaid
xychart-beta
    title "birdnet-team/BirdBox 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-22"]
    y-axis "stars" 47 --> 53
    line [48, 49, 50, 51, 52, 52]
```

2026-11-23 48 → 2026-12-22 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f7853ae56699` · [字段定义](../../DATASET.md)*
