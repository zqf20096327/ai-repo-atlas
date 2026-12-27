# LibreYOLO/libreyolo

⭐ 1,146 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/LibreYOLO/libreyolo) · [官网](https://www.libreyolo.com/) · 组织维护 · 中文 README

**MIT 许可的计算机视觉库：训练、推理与导出 CV 模型**

MIT 许可的开源计算机视觉库，提供训练、推理与导出三大能力，通过 pip 安装并以 Python API 和 CLI 使用。按任务组织 154 个模型家族、23 类任务，覆盖检测、实例/语义/全景分割、姿态、深度、OCR、开放词汇检测、图像与 3D 生成等。权重从 Hugging Face 下载，支持 HF_ENDPOINT 镜像变量以应对网络受限环境；训练支持多 GPU、LoRA、蒸馏、混合精度等；导出支持 14 种格式及 Triton/DeepStream 配置生成。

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

- 按任务组织 154 个模型家族、23 类任务的模型矩阵
- 训练支持多 GPU、LoRA、层冻结、蒸馏、混合精度、早停
- 导出 14 种格式（ONNX、TensorRT、OpenVINO、TFLite、RKNN 等）及 Triton/DeepStream 配置
- 推理来源支持摄像头、RTSP 流、视频、目录、YouTube URL、屏幕捕获

## 适用场景

- 训练自定义目标检测/分割模型并导出到边缘设备格式
- 对摄像头或 RTSP 视频流做实时检测推理
- 在中国大陆网络环境下通过 HF 镜像下载模型权重

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: LibreYOLO is an MIT licensed computer vision library to train, run, and export computer vision models.
> L144:   ROOT(["<big><big><b>LibreYOLO</b></big></big><br/><small>154 model families, 23 tasks</small>"])

## 星数曲线

```mermaid
xychart-beta
    title "LibreYOLO/libreyolo 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1064 --> 1153
    line [1071, 1072, 1073, 1076, 1077, 1079, 1080, 1085, 1092, 1096, 1100, 1101, 1103, 1106, 1111, 1112, 1116, 1125, 1130, 1133, 1141, 1145, 1146, 1146]
```

2026-11-28 1,071 → 2026-12-27 1,146（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `da35f3e96b35` · [字段定义](../../DATASET.md)*
