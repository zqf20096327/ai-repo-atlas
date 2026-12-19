# eulercodes/edepth

⭐ 42 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/eulercodes/edepth) · 个人维护

**研究者的单目深度估计 PyTorch 训练库**

以 DINOv2 编码器加 DPT 解码器的架构，从单张 RGB 图像生成全分辨率深度图，支持相对（仿射不变）与米制两种深度模型及对应损失与评估协议。安装后提供 train/predict/benchmark/export 等 CLI 命令与 Python API，支持任意输入分辨率、多 GPU 训练与 ONNX 导出及 int8/fp16 量化导出。以 git clone 源码方式安装，需 Python 3.10+ 与 PyTorch 2.1+。README 声明当前无预训练权重、未发布精度指标，仅给出参数量与速度测量。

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

- 一套代码训练 relative（仿射不变视差）与 metric（米制深度）两种模型
- DINOv2 编码器（timm 下载权重）+ 四级特征金字塔 DPT 解码器
- ONNX 导出与 fp16/int8 量化导出（面向边缘设备）
- 100+ CPU 离线自动化测试覆盖流水线

## 适用场景

- 在 KITTI/NYU Depth v2 格式数据上训练自己的单目深度模型
- 将深度模型导出为 ONNX 或量化模型部署到边缘设备
- 基于 DINOv2+DPT 架构做深度估计方向的实验与研究

## 场景标签

`模型训练` `模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L8: **edepth** estimates depth from a single RGB image. A DINOv2 vision transformer
> L10: into a full-resolution depth map. One codebase trains two kinds of model:

## 星数曲线

```mermaid
xychart-beta
    title "eulercodes/edepth 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-16 42 → 2026-12-19 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9e8a81437d19` · [字段定义](../../DATASET.md)*
