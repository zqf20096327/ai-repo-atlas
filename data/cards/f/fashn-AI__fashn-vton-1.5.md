# fashn-AI/fashn-vton-1.5

⭐ 431 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/fashn-AI/fashn-vton-1.5) · [官网](https://fashn.ai/research/vton-1-5) · 组织维护

**给电商/时尚开发者的免遮罩像素级虚拟试穿模型与推理代码**

FASHN AI 发布的虚拟试穿（virtual try-on）模型 v1.5，输入人物图与服装图，直接在像素空间生成穿着该服装的写实图像，无需分割遮罩；服装输入支持真人模特照与平铺商品图。仓库提供最小推理代码：git clone 安装后下载约 2 GB 模型权重（含 DWPose 姿态检测 ONNX 模型），通过 Python Pipeline 或 CLI 调用，支持上衣/下装/连体三类服装；GPU 可用时自动启用，Ampere+ GPU 以 bf16 运行，旧硬件或 CPU 回退 float32。公司另提供商用时尚 AI API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免遮罩像素空间虚拟试穿，输入人物图+服装图生成试穿图像
- 支持模特照与平铺商品图两类服装输入
- 提供 Python Pipeline 与 CLI 两种推理方式
- GPU 自动启用，Ampere+ 以 bf16 运行，CPU 回退 float32

## 适用场景

- 给电商商品图生成模特试穿效果
- 用平铺服装图生成穿着展示图
- 研究虚拟试穿模型的本地推理实验

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: Virtual try-on model that generates photorealistic images directly in pixel space without requiring segmentation ma
> L14: This repo contains minimal inference code to run virtual try-on with the FASHN VTON v1.5 model weights. Given a per
> L80: FASHN provides a suite of fashion AI APIs including virtual try-on, model generation, image-to-video, and more. See

## 星数曲线

```mermaid
xychart-beta
    title "fashn-AI/fashn-vton-1.5 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 383 --> 435
    line [387, 389, 393, 394, 397, 399, 402, 403, 407, 411, 414, 415, 416, 418, 422, 425, 426, 430, 431]
```

2026-11-17 387 → 2026-12-16 431（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6ed9bc632a89` · [字段定义](../../DATASET.md)*
