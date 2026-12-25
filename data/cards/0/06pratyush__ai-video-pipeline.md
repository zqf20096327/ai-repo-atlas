# 06pratyush/ai-video-pipeline

⭐ 20 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/06pratyush/ai-video-pipeline) · [官网](https://06pratyush.github.io/ai-video-pipeline/) · 个人维护

**本地 GPU 文字脚本生成配乐配字幕成片 MP4 的视频生成器**

面向 Windows/Linux/macOS 的本地 AI 视频生成应用：粘贴脚本、选择预设 Skill 后在自有 GPU 上产出带旁白、画面、音乐、字幕与调色的 MP4。流水线由多个本地模型组成——Gemma（经 Ollama）改写脚本、FLUX 生成关键帧、Wan2.2 经 ComfyUI 生成视频片段、RIFE 插帧至 48 fps、Kokoro TTS 配音、faster-whisper 做逐词字幕对齐、ACE-Step 配乐、FFmpeg NVENC 合成。提供安装包与源码运行两种方式，要求 NVIDIA GPU（最低 8 GB VRAM），AMD GPU 暂不支持。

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

- 七阶段本地流水线：脚本改写、关键帧、视频片段、插帧、配音、配乐、合成
- 角色一致性机制：FLUX 先绘制角色设定图与各场景首帧，Wan2.2 从关键帧起动画
- 逐词同步字幕（faster-whisper 时间戳）与 7 种内置风格预设 Skill
- 按 VRAM 自动降级的调度与断点续渲（逐阶段跳过已完成文件）

## 适用场景

- 为自己的 YouTube 讲解/教程视频生成本地成片
- 批量制作 TikTok/Reels 竖屏短视频
- 在无网络或数据不能外传的环境下渲染视频
- 长期整夜排队渲染多个视频项目

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L30: **AI Video Studio is a free, open-source, local AI video generator for Windows, Linux and macOS.**
> L31: You paste a text script, pick a style preset, and it produces a finished MP4 — narrated, scored,
> L40: first frame, Wan2.2 animates those frames through

## 星数曲线

```mermaid
xychart-beta
    title "06pratyush/ai-video-pipeline 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 10 --> 21
    line [11, 12, 13, 14, 15, 16, 18, 19, 20, 20]
```

2026-11-26 11 → 2026-12-25 20（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1c5521777657` · [字段定义](../../DATASET.md)*
