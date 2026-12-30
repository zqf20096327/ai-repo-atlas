# hajdu-patrik/peppycut

⭐ 125 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/hajdu-patrik/peppycut) · [官网](https://peppycut.vercel.app) · 个人维护

**本地运行的 AI 视频剪辑器：长视频转带字幕竖屏短视频**

Peppycut 是在本机运行的开源 AI 视频剪辑工具，把长视频、播客和直播流切成带逐字动画字幕的 9:16 竖屏片段，面向 TikTok/Shorts/Reels 发布者。流程为 yt-dlp 拉流 → Demucs 人声分离 → Whisper 转录与词对齐 → Qwen3-14B（经 Ollama）挑选高钩子片段并全局重排 → 虚拟相机取景 → NVENC 渲染与响度处理。提供聊天 Web 应用、CLI（peppycut clip）与局域网手机配对；LLM 可切换 ollama/openrouter/claude 等，支持 CPU 运行，推荐 NVIDIA 12-16 GB VRAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM（Qwen3-14B/Ollama）挑选片段并全局重排，可切 openrouter/claude 等
- Whisper 转录 + MMS_FA 词对齐，逐字动画字幕与词边界紧剪
- 虚拟相机：镜头检测、YuNet 人脸与主动说话者跟踪
- 聊天代理用自然语言编辑片段，每次修改保留为新版本

## 适用场景

- 把播客和直播录像批量剪成竖屏短视频
- 用聊天指令对生成的片段做追加编辑
- 在局域网内用手机发起和管理剪辑任务
- 以 campaign 方式追踪多个发布账号的播放数据

## 场景标签

`图像视频处理` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22: **Peppycut** is a free, open-source AI video clipper that runs on your own computer. It turns long videos and strea
> L26: * **picks the moments with the strongest hooks** with a local LLM (Qwen3-14B through Ollama), ranked against each o
> L107: link (yt-dlp, ≤4K SDR) or file ─► Demucs voice isolation ─► Whisper large-v3-turbo, the clips again with large-v3 

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/peppycut 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 120 --> 126
    line [121, 125]
```

2026-12-28 121 → 2026-12-30 125（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `0d482aa035ce` · [字段定义](../../DATASET.md)*
