# birdnet-team/BirdBox

⭐ 52 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/birdnet-team/BirdBox) · [官网](https://birdnet-team.github.io/BirdBox/) · 组织维护

**给声学研究者：用目标检测模型识别音频中的鸟鸣**

BirdBox 是一个用深度学习检测并评估音频录音中鸟鸣的系统：将频谱图作为图像输入，用 YOLO 目标检测模型在时间与频率维度上定位鸟类发声。以 pip 包发布（Python 3.12），提供 CLI（birdbox-detect）、API 与浏览器端 Demo，Demo 在本地设备运行模型、无需上传。项目仍处于活跃开发阶段，性能可能变化。代码 MIT 许可，项目整体 AGPL-3.0。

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

- 基于 YOLO 在频谱图上检测并定位鸟鸣（时间/频率）
- pip 安装，提供 CLI 与 API
- 浏览器端 Demo 在本地设备运行模型，无需上传
- 提供多模型及对应指标列表

## 适用场景

- 对野外录音进行鸟鸣检测分析
- 生态声学研究中定位鸟类发声的时间与频段
- 在浏览器中试用模型并导出检测框

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: BirdBox is a comprehensive system for detecting and evaluating bird calls in audio recordings using deep learning. I
> L11: ⚠️ **Note**: This project is still under active development. Performance may vary.

## 星数曲线

```mermaid
xychart-beta
    title "birdnet-team/BirdBox 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-20"]
    y-axis "stars" 47 --> 53
    line [48, 49, 50, 51, 52, 52]
```

2026-11-21 48 → 2026-12-20 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `23a85acc14b0` · [字段定义](../../DATASET.md)*
