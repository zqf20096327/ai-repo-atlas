# ultralytics/yolo11

⭐ 62 · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/ultralytics/yolo11) · [官网](https://platform.ultralytics.com/ultralytics/yolo11) · 组织维护 · 中文 README

**开发者用 YOLO11 快速上手页：六类视觉任务的发现与安装入口**

该仓库是 YOLO11 的轻量发现页（discovery page），规范实现、发布、issue 与 PR 均维护于 ultralytics/ultralytics。README 提供安装命令、CLI 与 Python 用法示例，列出检测、实例分割、分类、姿态估计、旋转框检测五类任务的模型权重表（首次使用时自动下载），并指引文档、导出格式（TensorRT/ONNX/CoreML/TFLite）与许可信息。支持 Python>=3.8 与 PyTorch 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 一条命令即可运行预测（yolo predict）
- 五类任务模型权重表，首次使用自动下载
- 支持 TensorRT/ONNX/CoreML/TFLite 等导出格式
- 双许可：AGPL-3.0 与企业许可

## 适用场景

- 在 Python 或 CLI 中运行目标检测与实例分割
- 训练、验证并导出视觉模型用于部署
- 查找 YOLO11 各任务预训练权重

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L16: Ultralytics YOLO11 is available
> L17: through the official Ultralytics YOLO package. It supports object
> L21: This repository is a lightweight discovery page for YOLO11. The canonical implementation, package releases, model

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/yolo11 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-22", "2026-12-23"]
    y-axis "stars" 47 --> 63
    line [48, 49, 50, 51, 54, 55, 56, 57, 61, 62, 62]
```

2026-11-24 48 → 2026-12-23 62（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `23bf744c30fb` · [字段定义](../../DATASET.md)*
