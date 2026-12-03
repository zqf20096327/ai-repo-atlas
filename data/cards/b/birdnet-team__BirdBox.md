# birdnet-team/BirdBox

⭐ 49 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/birdnet-team/BirdBox) · [官网](https://birdnet-team.github.io/BirdBox/) · 组织维护

**用深度学习模型检测音频中鸟鸣的声学分析系统**

BirdBox 是一个用于检测与评估音频录音中鸟鸣声的系统：将音频转为频谱图图像，用 YOLO 目标检测模型在时间和频率上定位鸟的鸣声。提供 CLI 与 API，文档含安装说明、模型指标与交互式演示；浏览器 Demo 可在本地运行 Just-Bird 与 Birds-With-Labels 模型，无需安装与上传，支持调节置信度、编辑检测框并导出结果。项目仍在开发中，性能可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对频谱图图像应用 YOLO 目标检测定位鸟声
- 提供 CLI 与 API 及模型指标文档
- 浏览器 Demo 无需安装与上传即可本地运行模型
- 检测框可人工审阅编辑并导出为 BirdBox 格式

## 适用场景

- 对野外录音进行鸟鸣检测定位
- 声学分析与科研中引用并评估检测结果
- 在浏览器中直接试跑鸟声检测模型

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: BirdBox is a comprehensive system for detecting and evaluating bird calls in audio recordings using deep learning. I
> L27: Try the Demo in your browser: it runs the Just-Bird model (or Birds-With-Labels, from the model menu) on your devic
> L11: ⚠️ **Note**: This project is still under active development. Performance may vary.

## 星数曲线

```mermaid
xychart-beta
    title "birdnet-team/BirdBox 星数(近 7 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-26", "2026-12-03"]
    y-axis "stars" 43 --> 50
    line [46, 44, 46, 47, 48, 49, 49]
```

2026-10-31 46 → 2026-12-03 49（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `684496db8d60` · [字段定义](../../DATASET.md)*
