# LibreYOLO/libreyolo

⭐ 1,225 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/LibreYOLO/libreyolo) · [官网](https://www.libreyolo.com/) · 个人维护 · 中文 README

**统一接口训练/推理/导出视觉模型的 MIT 开源库**

LibreYOLO 是一个 MIT 许可的计算机视觉库，用统一 API 训练、推理与导出视觉模型。覆盖 155 个模型家族、23 个任务（检测、实例/语义/全景分割、姿态、深度、OCR、开放词汇 VLM、图像/3D 生成等），提供 Python API 与 CLI；支持多 GPU、LoRA、蒸馏等训练选项；模型可从 Hugging Face 按仓库名加载，并可导出为 14 种格式及 NVIDIA Triton/DeepStream 服务配置；提供 extras 分组的可选后端与权重镜像方案。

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

- 155 个模型家族、23 个任务的统一训练/推理/导出接口
- 导出 14 种格式（ONNX、TensorRT、OpenVINO、CoreML 等）及 Triton/DeepStream 配置
- 支持摄像头、RTSP、视频、屏幕、YouTube 等多种推理输入源
- 支持 HF_ENDPOINT 镜像变量以处理 Hugging Face 访问受阻场景

## 适用场景

- 训练自定义目标检测/分割/姿态模型并导出到边缘端部署
- 用同一套代码在多个视觉模型家族间切换推理
- 在中国大陆网络环境下通过镜像下载模型权重

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: LibreYOLO is an MIT licensed computer vision library to train, run, and export computer vision models.
> L145:   ROOT(["<big><big><b>LibreYOLO</b></big></big><br/><small>155 model families, 23 tasks</small>"])

## 星数曲线

```mermaid
xychart-beta
    title "LibreYOLO/libreyolo 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1063 --> 1228
    line [1076, 1077, 1079, 1080, 1085, 1092, 1096, 1100, 1101, 1103, 1106, 1111, 1112, 1116, 1125, 1130, 1133, 1141, 1145, 1146, 1199, 1215, 1215]
```

2026-12-03 1,076 → 2027-01-02 1,215（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c0b939dd50b2` · [字段定义](../../DATASET.md)*
