# Rimagination/h3lite

⭐ 547 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Rimagination/h3lite) · 个人维护 · 中文 README

**用 MiniMax H3 与 ComfyUI 在本机生成有声视频的 AI 助手技能**

以 Codex Skill 与 MCP 服务形式提供的工作流集合：把文字提示、开场图或参考素材交给 AI 助手，经本机 ComfyUI 调用 MiniMax H3 生成带同步音轨的视频，覆盖文生视频、图生视频、首尾帧与参考素材四条路线。按显卡显存提供 Set A/B/C 三档模型组件集，另含 Blender 白模预演、逐镜生成的短片工作流与浏览器工作台。首次使用以 Windows + NVIDIA 为起点，Linux 与 Intel Mac 流程未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- T2VA/I2VA/FL2VA/Ref2VA 四条生成路线，音轨随画面一起生成
- 按显存选模型：Set A 8 GB 低显存、Set B FP8、Set C 加速档
- Blender 白模预演与 ShotSpec 多机位 previz 作为运动参考
- 短片工作流：分镜设定、逐镜排队生成、逐镜验收与剪辑

## 适用场景

- 在自己电脑上用文字或一张图生成带声音的短视频
- 给 AI 助手配置后用对话方式驱动本机视频生成
- 用白模预演控制运镜，逐镜生成一部多镜头短片

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: **Generate video with audio locally using MiniMax H3 and ComfyUI.** Start with text or an opening frame. H3 Lite che
> L11: **H3 Lite 让你在自己的电脑上制作有声 AI 视频。** 告诉 AI 助手你想拍什么，或给它一张图作为开场。助手会根据你的显卡选择合适的方案，用 MiniMax H3 生成带环境声、音效或对白的片段。想做一条多镜头短片，也
> L79: 先按 **NVIDIA 显卡的显存**选一组模型。系统内存和工作流也会影响可用分辨率。先跑通 640×352，再尝试更大的画面。用 `h3-workstation` 检查显卡、模型组件和 ComfyUI 环境。

## 星数曲线

```mermaid
xychart-beta
    title "Rimagination/h3lite 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 546 --> 548
    line [547, 547]
```

2026-12-21 547 → 2026-12-22 547（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `60a9a90aba0c` · [字段定义](../../DATASET.md)*
