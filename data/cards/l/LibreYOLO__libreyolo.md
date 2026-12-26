# LibreYOLO/libreyolo

⭐ 1,146 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/LibreYOLO/libreyolo) · [官网](https://www.libreyolo.com/) · 组织维护 · 中文 README

**MIT 许可的计算机视觉库：训练、推理与导出视觉模型**

MIT 许可的计算机视觉库，覆盖训练、推理和导出三类核心功能：Python API 与 CLI 支持多 GPU、LoRA、蒸馏等训练方式，输入源涵盖摄像头、RTSP 流、视频、目录、YouTube URL 与屏幕采集，并可导出 ONNX、TensorRT、OpenVINO 等 12 种格式，支持 Triton 服务与 DeepStream 配置生成。按任务组织 151 个模型家族、23 个任务，从检测、分割、姿态到 OCR、深度估计、图像生成。权重从 Hugging Face 下载，提供 HF_ENDPOINT 镜像配置以应对大陆网络受限情况。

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

- 覆盖 151 个模型家族、23 个任务（检测/分割/姿态/OCR/深度等）
- 12 种导出格式及 Triton 服务、DeepStream 配置生成
- 多源推理输入：摄像头、RTSP、视频、YouTube URL、屏幕采集
- 支持 HF_ENDPOINT 镜像变量下载权重

## 适用场景

- 训练自定义目标检测/分割模型
- 摄像头与 RTSP 视频流实时推理
- 导出模型部署到边缘设备或推理服务
- 在中国大陆网络环境下载模型权重

## 场景标签

`目标检测` `OCR` `图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: LibreYOLO is an MIT licensed computer vision library to train, run, and export computer vision models.
> L143:   ROOT(["<big><big><b>LibreYOLO</b></big></big><br/><small>151 model families, 23 tasks</small>"])

## 星数曲线

```mermaid
xychart-beta
    title "LibreYOLO/libreyolo 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1060 --> 1153
    line [1067, 1071, 1072, 1073, 1076, 1077, 1079, 1080, 1085, 1092, 1096, 1100, 1101, 1103, 1106, 1111, 1112, 1116, 1125, 1130, 1133, 1141, 1145, 1146]
```

2026-11-27 1,067 → 2026-12-26 1,146（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4e06e11115c8` · [字段定义](../../DATASET.md)*
