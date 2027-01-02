# Mantux775/NVAI-open

⭐ 113 · Swift · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Mantux775/NVAI-open) · [官网](https://github.com/Mantux775/NVAI-open/releases) · 个人维护

**在本地 PC/Mac 上生成图像、视频、语音、音乐与 3D 模型的创作工作室**

面向影视与多媒体创作者的本地生成工作室：以类视频编辑器界面（媒体栏、预览、时间线）组织工作流，覆盖文生图、图生视频（含对白口型）、语音克隆、音乐与音效生成、照片转 3D GLB 模型等环节，支持 LoRA 导入与自训练、角色卡保持跨镜头一致、绿幕合成与竖版输出。核心基于 MCP 构建，可由 Claude Code 等 AI agent 通过 MCP 调用生成功能。提供 Windows 安装包与 macOS 签名 dmg，模型本地运行，MiniMax H3 在部分地区需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条句子生成包含场景、配音与音乐的短片，支持角色卡保持人物一致
- LTX-2.5 一次生成 1080p 带语音与音效的视频，MiniMax H3、MAGI-2、Wan 2.2 可选
- 支持 FLUX 3、Qwen-Image 等多个本地图像模型，可加载 Hugging Face/Civitai 的 LoRA
- MCP 核心，Claude Code 等 agent 可代为生成图像、声音或短片

## 适用场景

- 在本地把一张照片扩展成动画短片或音乐视频
- 克隆自己的声音为多语言旁白配音
- 把单张照片转成 Unity/Blender 可用的 GLB 3D 模型
- 通过 AI agent 以对话方式驱动整套生成流程

## 场景标签

`图像生成` `视频生成` `语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3:  Privacy first: a studio for films, images, voices, music and 3D models that runs on your own computer.
> L5:  What you make stays with you: no cloud, no subscription, no credits. Your own graphics card does the work. The inte
> L47:  A ship captain in a storm calls out his line Video with sound LTX-2.5 makes picture, speech and sounds in one go, 

## 星数曲线

```mermaid
xychart-beta
    title "Mantux775/NVAI-open 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 55 --> 118
    line [60, 62, 63, 64, 72, 76, 82, 83, 84, 89, 91, 92, 93, 94, 96, 97, 102, 110, 113, 113]
```

2026-12-03 60 → 2027-01-02 113（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c66827d4be2f` · [字段定义](../../DATASET.md)*
