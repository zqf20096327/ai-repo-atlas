# asigatchov/fast-volleyball-tracking-inference

⭐ 79 · Python · NOASSERTION · 推送 2026-11-12 · [GitHub](https://github.com/asigatchov/fast-volleyball-tracking-inference) · 个人维护

**排球球体检测与追踪推理管线，CPU 实时输出坐标与集锦视频**

一条排球视频处理管线：ONNX 模型检测球体坐标写入 CSV，随后计算回合轨迹、合成或拆分回合片段，并生成以球轨迹为中心的 9:16 竖屏集锦；另提供带球场感知的变体，结合球员检测识别触球动作并区分回合与发球交接。默认 CPU 运行（OpenVINO/onnxruntime），附 GPU Docker 镜像；提供多个 ONNX 模型及其在 Intel i5-10400F 上的 F1/Precision/Recall/CPU FPS 基准表与复现脚本。安装依赖 uv（git clone + uv sync），MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四步管线：检测→轨迹计算→片段处理→竖屏集锦生成
- CPU 上的 ONNX/OpenVINO 推理，附多模型基准表（F1/CPU FPS）
- 球场感知变体：识别触球技术并区分回合与发球交接
- 交互式回合复核工具 show_rally 与 GPU Docker Compose 路径

## 适用场景

- 从排球比赛视频批量提取球坐标 CSV 做运动分析
- 自动剪辑以球轨迹为中心的竖屏比赛集锦
- 计算机视觉研究中的检测/追踪基准复现

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: High-speed pipeline for volleyball ball detection, rally extraction, and automatic generation of 9:16 reels.
> L12: 1. `src/inference_onnx_seq_gray_v2.py` -> detects ball and writes `ball.csv` (and optional `predict.mp4`).
> L171: - runtime: OpenVINO on CPU (Intel Core i5-10400F, 12 threads)

## 星数曲线

```mermaid
xychart-beta
    title "asigatchov/fast-volleyball-tracking-inference 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-22", "2026-11-28", "2026-12-03"]
    y-axis "stars" 71 --> 80
    line [73, 75, 72, 75, 76, 77, 78, 79, 79]
```

2026-10-31 73 → 2026-12-03 79（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `283108e24e20` · [字段定义](../../DATASET.md)*
