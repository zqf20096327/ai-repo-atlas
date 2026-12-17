# ultralytics/yolo26

⭐ 212 · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/ultralytics/yolo26) · [官网](https://platform.ultralytics.com/ultralytics/yolo26) · 组织维护

**为开发者提供 YOLO26 视觉模型的检测、分割、跟踪等任务入口**

本仓库是 Ultralytics YOLO26 的轻量发现页，规范实现、包发布、模型下载与 issue 均在 ultralytics/ultralytics 维护。通过 pip 安装 ultralytics 包（Python>=3.8、PyTorch），以 Python 与 CLI 两种工作流运行；支持目标检测、实例/语义分割、深度估计、分类、姿态估计、旋转框检测与跟踪，模型权重首次使用时自动下载。提供 TensorRT、ONNX、CoreML、TFLite 等导出集成。双许可：AGPL-3.0 与企业许可。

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

- 支持检测、实例/语义分割、深度估计、分类、姿态、OBB、跟踪七类任务
- CLI 一行命令即可运行预测
- 模型权重首次使用时自动从官方资产发布下载
- 导出格式支持 TensorRT、ONNX、CoreML、TFLite

## 适用场景

- 一行 CLI 命令快速跑通图像目标检测
- 为业务数据训练检测/分割/姿态模型
- 将模型导出为 TensorRT/ONNX/CoreML/TFLite 用于部署

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L18: through the official Ultralytics YOLO package. It supports object
> L22: This repository is a lightweight discovery page for YOLO26. The canonical implementation, package releases, model
> L58: pip install ultralytics

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/yolo26 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 173 --> 212
    line [176, 177, 179, 180, 182, 183, 185, 186, 187, 189, 190, 192, 195, 196, 197, 202, 203, 204, 206, 208, 209]
```

2026-11-18 176 → 2026-12-17 209（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8e3c681199c2` · [字段定义](../../DATASET.md)*
