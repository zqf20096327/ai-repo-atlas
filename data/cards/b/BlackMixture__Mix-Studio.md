# BlackMixture/Mix-Studio

⭐ 312 · JavaScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/BlackMixture/Mix-Studio) · [官网](https://blackmixture.com) · 组织维护

**给 ComfyUI 用户的图形化图像视频生成工作区**

本地 Web 界面，构建并提交 ComfyUI API 图，覆盖图像生成、区域提示、图像编辑、视频生成、动作迁移与超分辨率等工作流。支持桌面与手机同网络或经 Tailscale 访问，复用已有 ComfyUI 安装、模型与自定义节点，画廊保持本地。策展模型族包括 Krea 2、Flux 2 Klein、Qwen Image 系列等。Windows/macOS 提供安装包，Linux 从源码运行；NVIDIA GPU 支持完整工作流，Apple Silicon 与 AMD ROCm 为受限或实验性子集。GPLv3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 构建并提交 ComfyUI API 图：图像生成、区域提示、编辑、视频、动作迁移、超分
- 手机触屏工作区，支持同 Wi-Fi 与 Tailscale 远程提交提示词
- 复用已有 ComfyUI 安装、模型、自定义节点与队列
- 照片到 3D 实验工作流（H3 orbit + Gaussian splat，PLY 导出）

## 适用场景

- 不想手工搭建节点图，通过焦点控件直接生成图像和视频
- 在手机上向家里 GPU 机器提交提示词并回传结果
- 复用已有 ComfyUI 模型与自定义节点，获得带队列、库与元数据的工作区
- 对生成结果做超分放大与前后对比查看

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L14: Mix Studio is a local web interface that builds and submits ComfyUI API graphs for image generation, regional promp
> L35: Windows with NVIDIA supports the full curated workflow set. Linux with NVIDIA is supported through an existing sour

## 星数曲线

```mermaid
xychart-beta
    title "BlackMixture/Mix-Studio 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 305 --> 313
    line [307, 306, 308, 309, 308, 307, 308, 309, 310, 312, 312]
```

2026-11-28 307 → 2026-12-27 312（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `abe3987b88b4` · [字段定义](../../DATASET.md)*
