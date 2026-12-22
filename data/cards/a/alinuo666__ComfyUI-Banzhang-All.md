# alinuo666/ComfyUI-Banzhang-All

⭐ 177 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/alinuo666/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**ComfyUI 插件包：用 MiniMax H3 生成视频，6GB 显存三采高清**

面向 ComfyUI 的中文自定义节点包，围绕 MiniMax H3 模型做视频生成：提供三采（three-pass）工作流以在 6GB 显存 GPU 上产出高清视频，功能包括多段无缝续接、Director Studio、AI Producer Hub、Omni Model Loader、显存管理、换脸、超分与 RIFE 插帧。附带 3 个现成工作流 JSON；模型权重与 NVIDIA VFX/DLSS/Topaz 专有引擎不随仓库分发，需另行获取，缺引擎时相关节点保持不激活。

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

- 三采工作流支持 6GB 显存 GPU 产出高清视频
- Omni Model Loader 单节点加载 UNet、CLIP、视频/音频 VAE
- 多段无缝续接、音频驱动与多图驱动一键 MV 工作流
- 换脸、超分、RIFE 插帧与智能镜头切分/合并节点

## 适用场景

- 在低显存消费级 GPU 上用 MiniMax H3 生成视频
- 制作多段续接的短剧、广告或音乐 MV
- 对已生成视频做换脸、超分与补帧后期处理

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L43: - **ComfyUI-H3-Motion-Context** (GPLv3): Director Studio's latent-continuation math, tensor slicing and grid checks
> L164: - Reworked to a pure img2img route: dropped CLIP / prompt refit / ref2video calls — second-pass stage time 4m14s →

## 星数曲线

```mermaid
xychart-beta
    title "alinuo666/ComfyUI-Banzhang-All 星数(近 23 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 71 --> 186
    line [80, 82, 87, 90, 97, 98, 100, 101, 103, 104, 106, 116, 148, 153, 155, 160, 165, 167, 169, 170, 172, 175, 177]
```

2026-11-23 80 → 2026-12-22 177（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `eef37bf6265a` · [字段定义](../../DATASET.md)*
