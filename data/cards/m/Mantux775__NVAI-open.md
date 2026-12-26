# Mantux775/NVAI-open

⭐ 96 · Swift · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Mantux775/NVAI-open) · [官网](https://github.com/Mantux775/NVAI-open/releases) · 个人维护

**本地运行的工作室应用：在个人电脑上生成图像、有声视频、语音、音乐与 3D 模型**

MIT 许可的桌面应用（Windows 安装包与 macOS Apple Silicon 签名包），提供类视频编辑器界面（媒体库、预览、时间线），支持从场景构建整段视频、照片转动画电影、肖像说话、唱歌合成、LoRA 管理、音频分离与修复、图像转 GLB 3D 模型等功能。底层调用 FLUX 3、Qwen-Image、LTX-2.5、TRELLIS.2、MiniMax H3 等模型，全部在本地显卡上运行；另通过 MCP 暴露接口供 Claude Code、Cursor 等 agent 生成资产。README 注明无内置内容过滤，用户对产出负责。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景式视频构建、剪辑与显卡编码导出，角色卡保持跨镜头一致性
- 本地生成图像（FLUX 3、Qwen-Image 等）、有声视频（LTX-2.5）、22 种语言语音与音乐
- 支持通过 MCP 让 Claude Code、Cursor 等 agent 直接创建资产
- 支持 LoRA 读取、图像修复、音频分离/取证与 TRELLIS.2 图像转 3D

## 适用场景

- 在我的 PC/Mac 上离线制作带旁白和配乐的动画短片
- 把照片做成会说话的肖像或用我自己的声音重唱一首歌
- 为 Unity/Blender 从图片生成带纹理的 3D 模型
- 让 Claude Code 或 Cursor 在做项目时通过 MCP 直接生成素材

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  Privacy first: a studio for films, images, voices, music and 3D models that runs on your own computer.
> L33: - **Studio:** build a whole video from scenes, cut it and export it with your graphics card's encoder.
> L47: - **AI agents:** Claude Code, WorkBuddy, Cursor and other agents create your assets over MCP while they work on you

## 星数曲线

```mermaid
xychart-beta
    title "Mantux775/NVAI-open 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 34 --> 101
    line [39, 40, 45, 47, 55, 60, 62, 63, 64, 72, 76, 82, 83, 84, 89, 91, 92, 93, 94, 96]
```

2026-11-27 39 → 2026-12-26 96（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `df0b1c133fe0` · [字段定义](../../DATASET.md)*
