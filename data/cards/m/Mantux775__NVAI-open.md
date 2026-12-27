# Mantux775/NVAI-open

⭐ 102 · Swift · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Mantux775/NVAI-open) · [官网](https://github.com/Mantux775/NVAI-open/releases) · 个人维护

**本地运行的图像/视频/语音/音乐/3D 全模态生成工作室**

面向个人创作者的本地 AI 生成工作室，以视频编辑器式界面（媒体库、预览、时间轴）组织从图像生成、带声音的视频、语音、音乐到 3D 模型的全流程制作。支持角色卡保持人物跨镜头一致，通过 FLUX 3、LTX-2.5、MiniMax H3、TRELLIS.2 等模型完成各环节生成；对 NVIDIA、AMD Radeon、Intel Arc 和 Apple Silicon 提供安装包，可按小时租用远程 GPU 处理超出本机能力的项目。MIT 许可，模型不过滤，不含内置审查。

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

- 视频编辑器式 Studio：场景构建、剪辑并以显卡编码器导出成片
- 角色卡（character sheet）机制保持人物/车辆/道具跨镜头一致
- 图像（FLUX 3、Qwen-Image 等）、视频（LTX-2.5、MiniMax H3）、语音（22 种语言）、音乐、3D（TRELLIS.2 生成 GLB）一体覆盖
- 支持 Claude Code、Cursor 等 agent 通过 MCP 调用生成资产，可租用远程 GPU

## 适用场景

- 从照片生成带旁白和音乐的动画短片
- 在同一项目中批量生成保持人物一致的视频镜头
- 本地生成图像、配音、音效与 3D 模型资产
- 通过 MCP 让 AI agent 在工作中直接创建素材

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  Privacy first: a studio for films, images, voices, music and 3D models that runs on your own computer.
> L33: - **Studio:** build a whole video from scenes, cut it and export it with your graphics card's encoder.
> L48: - **AI agents:** Claude Code, WorkBuddy, Cursor and other agents create your assets over MCP while they work on you

## 星数曲线

```mermaid
xychart-beta
    title "Mantux775/NVAI-open 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 35 --> 102
    line [40, 45, 47, 55, 60, 62, 63, 64, 72, 76, 82, 83, 84, 89, 91, 92, 93, 94, 96, 97]
```

2026-11-28 40 → 2026-12-27 97（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c96cb210d396` · [字段定义](../../DATASET.md)*
