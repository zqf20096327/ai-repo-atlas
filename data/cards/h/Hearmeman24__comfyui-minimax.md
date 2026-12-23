# Hearmeman24/comfyui-minimax

⭐ 10 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Hearmeman24/comfyui-minimax) · [官网](https://hearmemanai.com/runpod-templates/minimax-h3/) · 个人维护

**RunPod 模板：在 ComfyUI 中运行 MiniMax H3 视频+音频一体化生成**

由 HearmemanAI 发布的 RunPod 部署模板，通过环境变量控制启动时下载 MiniMax H3 模型并安装十四个预置工作流，覆盖文生视频、图生视频、参考生视频及升分辨率流程。H3 单次生成 768p、4–15 秒、24 fps 的画面与 32 kHz 立体声轨。可选启用 MiniMax H3 Image 与 P-H3 Image 图像工作流，支持 int8/fp8/nvfp4/bf16 四种量化档位。网络卷需至少 110 GB（bf16 需 200 GB 以上）。H3 Image 模型有独立的收入门槛商用许可条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次生成画面与 32 kHz 立体声音轨，无需单独 TTS 或对口型步骤
- 提供 14 个预置工作流（视频 6 个、RefMod 3 个、Upscaling 5 个）及可选图像工作流
- int8/fp8/nvfp4/bf16 四种量化档位经环境变量切换，工作流自动指向对应文件
- 六个工作流可在 BlockFlow Studio 的 Remote ComfyUI block 中运行

## 适用场景

- 在 RunPod 上一键部署带模型的 ComfyUI 生成视频
- 生成带对白、环境音与配乐的视频片段
- 用升分辨率工作流将草稿放大到 2K
- 加载自己的 CivitAI LoRA 和 checkpoint

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: MiniMax-H3 generates the picture and a 32 kHz stereo soundtrack in one pass. Dialogue, room tone,
> L43: |`download_minimax_h3`|true|Downloads the models and installs the fourteen MiniMax H3 workflows: six video workflow

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/comfyui-minimax 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bf78918490dc` · [字段定义](../../DATASET.md)*
