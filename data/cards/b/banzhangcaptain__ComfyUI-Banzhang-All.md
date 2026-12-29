# banzhangcaptain/ComfyUI-Banzhang-All

⭐ 289 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/banzhangcaptain/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**面向 ComfyUI 用户的 MiniMax H3 视频生成节点包**

针对 MiniMax H3 模型的 ComfyUI 自定义节点包，围绕三采（three-pass）工作流组织，使 6GB 显存显卡可运行高清视频生成。功能覆盖多段无缝续接、Director Studio 工作流、音频驱动与多图驱动一键 MV、SAM3 追踪的多角色换脸、超分与插帧，并提供显存预算管理、量化选项（int8/bf16 等）与逐级缓存机制。以 GPL-3.0-or-later 发布，模型权重需用户自行按其社区许可获取；安装方式为放入 custom_nodes 目录并重启。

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

- 三采工作流支持 6GB 显存运行高清视频生成
- 多段无缝续接与音频驱动、多图驱动一键 MV
- SAM3 追踪的多角色换脸与逐帧漂移控制
- Omni Model Loader 单节点加载 UNet/CLIP/VAE 并自动路由 GGUF

## 适用场景

- 在低显存消费级显卡上生成高清视频
- 制作音频驱动的音乐视频 MV
- 多角色换脸与视频超分、插帧后期处理
- 用现成工作流一键生成分段连续短片

## 场景标签

`视频生成` `模型量化` `人脸识别` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L7: Includes multi-segment continuation, Director Studio, the AI Producer Hub, pin-frame drift control, VRAM management,
> L20: 1. Put this repository into `ComfyUI/custom_nodes/ComfyUI-Banzhang-All`.

## 星数曲线

```mermaid
xychart-beta
    title "banzhangcaptain/ComfyUI-Banzhang-All 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 238 --> 293
    line [242, 275, 283, 284, 287, 289, 289]
```

2026-12-23 242 → 2026-12-29 289（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9db7d19e8641` · [字段定义](../../DATASET.md)*
