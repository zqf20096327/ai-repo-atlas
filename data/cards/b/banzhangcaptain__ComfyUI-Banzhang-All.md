# banzhangcaptain/ComfyUI-Banzhang-All

⭐ 287 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/banzhangcaptain/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**面向 ComfyUI 用户的 MiniMax H3 视频生成节点包**

中文界面的 ComfyUI 自定义节点包，围绕 MiniMax H3 模型的视频生成：三采（三遍式）工作流宣称在 6GB 显存 GPU 上出高清视频，另提供多段无缝续接、Director Studio 导演工作台、AI Producer Hub、音频驱动与多图驱动一键 MV、多角色换脸（SAM3 跟踪）、超分与 RIFE 插帧。节点安装进 ComfyUI/custom_nodes 后完全重启生效；模型权重（含地域与营收限制的 MiniMax H3 Community License）与 NVIDIA VFX/DLSS/Topaz 专有引擎需自行获取，缺失时相关节点保持不可用。仓库采用 GPL-3.0-or-later，生成内容可商用，闭源打包分发需另立协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三采工作流：6GB 显存 GPU 上生成高清视频
- 多段无缝续接与音频驱动/多图驱动一键 MV 流程
- SAM3 跟踪的多角色换脸、超分与 RIFE 插帧节点
- 内置 Tela 引擎的显存预算、量化（int8/bf16/w4a8 等）与采样加速选项

## 适用场景

- 在低显存 GPU 上用 ComfyUI 生成 MiniMax H3 视频
- 为短视频/广告制作多段续接成片与换脸素材
- 音频驱动的 MV 一键生成流程

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L55: - **ComfyUI-H3-Motion-Context** (GPLv3): Director Studio's latent-continuation math, tensor slicing and grid checks
> L56: - **MiniMax H3 model weights** (MiniMax H3 Community License, with territory and revenue restrictions), **NVIDIA VF

## 星数曲线

```mermaid
xychart-beta
    title "banzhangcaptain/ComfyUI-Banzhang-All 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 238 --> 291
    line [242, 275, 283, 284, 287]
```

2026-12-23 242 → 2026-12-27 287（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `41f2725e47c0` · [字段定义](../../DATASET.md)*
