# sofiakholina/sofiakholina-3D-Generation

⭐ 34 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/sofiakholina/sofiakholina-3D-Generation) · [官网](https://sofiakholina.taplink.ws/) · 个人维护

**ComfyUI 单图/多视图生成无纹理 3D 模型的工作流合集**

提供三套在 ComfyUI 中运行的 3D 生成工作流：TripoSplat（单图、结果精确但模型表面有方形痕迹）、Trellis（单图、表面平滑）、Pixal_MV（1–4 视图、支持多视角）。附 Windows 自动安装脚本 Install.bat（含诊断报告输出）及手动安装指引，要求 ComfyUI 0.45.0+ 与 6 GB VRAM 以上 NVIDIA 显卡。仓库本体为工作流文件与 s_tools 自定义节点，另提供配套的 3D 纹理生成工作流仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三套工作流：TripoSplat、Trellis（单图）与 Pixal_MV（1–4 视图）
- Windows 提供 Install.bat 自动安装并生成 diagnostic_report.txt 诊断文件
- 包含自研 s_tools 节点与合并 DINOv3 与 NAF 的模型权重文件
- 配套提供任意 3D 模型的纹理生成工作流仓库

## 适用场景

- 从一张照片在 ComfyUI 里生成可用的 3D 模型（无纹理）
- 用 1–4 个视角生成多视角 3D 模型
- 为已生成的无纹理 3D 模型补充纹理工作流

## 场景标签

 · 领域:3D 生成/内容创作工具

## 证据(README 行号)

> L5: **Генерация 3D-модели (без текстуры) по одному или нескольким видам в ComfyUI**
> L61: **Generate an untextured 3D model from one or more views in ComfyUI**

## 星数曲线

```mermaid
xychart-beta
    title "sofiakholina/sofiakholina-3D-Generation 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-20"]
    y-axis "stars" 3 --> 36
    line [5, 10, 14, 15, 24, 25, 26, 27, 28, 29, 32, 33, 34, 34]
```

2026-11-21 5 → 2026-12-20 34（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e216392382cc` · [字段定义](../../DATASET.md)*
