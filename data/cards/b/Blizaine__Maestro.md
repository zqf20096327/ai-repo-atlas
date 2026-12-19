# Blizaine/Maestro

⭐ 1,139 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Blizaine/Maestro) · [官网](https://pinokio.computer) · 个人维护

**本地运行的 AI 视频/图像/音乐创作工作室，面向创作者**

基于 WanGP 流水线的本地 AI 创作套件，包含三个模块：Studio 支持文本/参考驱动的视频、图像、音乐、语音与音效生成；Director 从一首歌或故事生成镜头计划、角色参考与关键帧，自动或逐阶段完成音乐短片制作；Editor 提供非破坏性多轨时间线剪辑与导出。内置 MCP 服务供外部 agent 提交任务，支持可选接入 ComfyUI、CivitAI LoRA 管理、GPU/VRAM 自动调优。安装依赖 Pinokio 启动器，需 Windows 或 Linux 加 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Studio/Editor/Director 三模块覆盖生成、规划、剪辑全流程
- 内置 MCP 服务，允许外部 agent 发现能力并提交 Studio/Director 任务
- Auto-Tune 按 GPU、VRAM、RAM 自动匹配生成设置
- 可选接入已有 ComfyUI 服务器与模型目录

## 适用场景

- 本地生成音乐短片并逐镜头修改重渲
- 用参考图/参考音频保持角色形象一致地批量出片
- 在时间线上完成剪辑、调色导出并将片段回送 AI 重生成

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: A one-click local AI **creative studio, director, and video editor** for creators. Maestro combines a modern interfa
> L13: Create with **Studio**, plan a production with **Director**, and finish it in the **Editor**. Local models run on y
> L24: - **Built-in AI writing.** Local language and vision models help develop prompts and plan productions, with models 

## 星数曲线

```mermaid
xychart-beta
    title "Blizaine/Maestro 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 971 --> 1154
    line [986, 989, 990, 999, 1006, 1015, 1020, 1026, 1034, 1038, 1046, 1055, 1059, 1068, 1080, 1091, 1096, 1113, 1117, 1122, 1124, 1126, 1130, 1136, 1139, 1139]
```

2026-11-20 986 → 2026-12-19 1,139（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8601b80e5805` · [字段定义](../../DATASET.md)*
