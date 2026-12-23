# atharv01h/Stickman-Studio

⭐ 74 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/atharv01h/Stickman-Studio) · [官网](https://stickmanstudio.netlify.app/) · 个人维护

**离线本地运行的火柴人讲解短视频生成编辑器**

面向 Windows 的开源视频编辑器：从文本脚本生成分镜与火柴人动画，支持角色调度、13 轨时间线、旁白配音（Kokoro 本地 TTS 或 SAPI 语音）、字幕高亮、水印 Brand Kit、批量渲染，导出 720p/1080p H.264 MP4。内置场景规划器可从主题起草脚本；本地 AI 部分通过内嵌 llama.cpp 运行时加载 GGUF 模型（Qwen2.5/Qwen3）实现场景指导与 Copilot 编辑。安装器自带 Python 运行时，安装后可完全离线使用，无需账号与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本→分镜→火柴人动画→MP4 的完整离线流程，无需 API key
- 内嵌 llama.cpp 运行时加载 Qwen GGUF 模型做场景指导与 Copilot 编辑
- 三种安装配置档：Kokoro INT8/FP16 TTS、MiniLM、Piper 语音可选
- NVIDIA NVENC 硬件编码，失败时自动回退 CPU libx264

## 适用场景

- 把脚本做成 faceless 频道的 Shorts/Reels 竖版视频
- 离线制作带旁白与字幕的讲解动画
- 批量排队渲染多个视频项目

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  Stickman Studio is a free, open-source video editor for Windows.
> L25: **Your projects stay on your PC.** Setup needs an internet connection to download components. Once installed, you c
> L105: For model-assisted scene direction and Copilot edits, open **Settings → AI Model** and download a GGUF model. The 

## 星数曲线

```mermaid
xychart-beta
    title "atharv01h/Stickman-Studio 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4 --> 80
    line [10, 13, 14, 15, 16, 18, 20, 23, 24, 25, 28, 31, 32, 33, 39, 40, 59, 69, 70, 73, 74]
```

2026-11-24 10 → 2026-12-23 74（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a3a600cb4f0d` · [字段定义](../../DATASET.md)*
