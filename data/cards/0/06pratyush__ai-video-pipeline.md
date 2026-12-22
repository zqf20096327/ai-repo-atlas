# 06pratyush/ai-video-pipeline

⭐ 20 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/06pratyush/ai-video-pipeline) · [官网](https://06pratyush.github.io/ai-video-pipeline/) · 个人维护

**本地 GPU 文本脚本生成配音字幕成片的开源视频生成器**

AI Video Studio 是本地运行的文生视频流水线：用户粘贴脚本并选择风格预设后，通过 Gemma（经 Ollama）改写提示词、FLUX 生成角色图与首帧、Wan2.2 经 ComfyUI 生成视频片段、RIFE 插帧到 48 fps、Kokoro TTS 配音、faster-whisper 逐词对齐字幕、ACE-Step 配乐、FFmpeg NVENC 合成，全流程在本机 GPU 上执行，无需 API key。提供 Windows/Linux/macOS 安装包与源码构建，要求 NVIDIA 8 GB VRAM 以上，AMD GPU 与 CPU 模式不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七阶段本地渲染流水线：脚本→配音→关键帧→片段→插帧→配乐→合成
- 角色一致性机制：FLUX 绘制角色表并生成每场景首帧，Wan2.2 从关键帧动画化
- Smart VRAM Routing：GPU 满载时自动降级，标题栏实时显存仪表
- 7 种内置风格 Skill 预设，支持自定义 JSON Skill 与批量渲染队列

## 适用场景

- 制作 YouTube 讲解、TikTok/Reels 短视频等解说内容
- 离线环境下渲染产品演示与教程视频
- 需要内容不出本机的私有视频生成流水线

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L30: **AI Video Studio is a free, open-source, local AI video generator for Windows, Linux and macOS.**
> L37: Every stage is local and runs on your GPU: Gemma via
> L161: Write a script. Pick a Skill. Hit Generate. Five to fifteen minutes later you have a finished MP4 with narration, 

## 星数曲线

```mermaid
xychart-beta
    title "06pratyush/ai-video-pipeline 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 9 --> 21
    line [10, 11, 12, 13, 14, 15, 16, 18, 19, 20, 20]
```

2026-11-23 10 → 2026-12-22 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `03c3da04fa0e` · [字段定义](../../DATASET.md)*
