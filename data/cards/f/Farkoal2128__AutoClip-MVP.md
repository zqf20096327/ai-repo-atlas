# Farkoal2128/AutoClip-MVP

⭐ 11 · PowerShell · MIT · 推送 2026-10-31 · [GitHub](https://github.com/Farkoal2128/AutoClip-MVP) · [官网](https://github.com/Farkoal2128/AutoClip-MVP/releases/latest) · 个人维护

**给主播/创作者用本地 AI 把长视频剪成带字幕的短视频**

面向 Windows 的本地优先视频剪辑桌面应用：转录录像、用 AI 建议高光片段、用户审阅编辑后导出 MP4。支持 Twitch VOD、YouTube 视频与本地录像导入，用 Whisper 转录并烧录样式化字幕，可导出 9:16/1:1/16:9 三种画幅。高光选择可用 Ollama 本地运行或可选云服务（仅接收转录文本）。通过 Windows 安装器安装，CPU 为默认配置，NVIDIA 为可选配置；不含直播监控与社交平台自动发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 高光检测基于转录文本，用户可自行审阅候选片段
- Whisper 转录与样式化字幕烧录，可选导出 SRT
- 本地 AI 工作流（Whisper + Ollama），无需付费 AI API
- 支持 Twitch VOD / YouTube URL / 本地录像三类来源

## 适用场景

- 把 Twitch VOD 剪成 YouTube Shorts 和 TikTok 短视频
- 把播客、教程长视频切成带字幕的竖屏片段
- 在本地处理录像，不把视频上传给 AI 服务

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: AutoClip transcribes your recording, uses AI to suggest highlight clips, lets
> L23: - **Local AI workflow:** use Whisper and Ollama for local processing without a paid AI API. Optional cloud provider

## 星数曲线

```mermaid
xychart-beta
    title "Farkoal2128/AutoClip-MVP 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-16", "2026-12-13", "2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 12
    line [3, 4, 10, 11, 11]
```

2026-11-10 3 → 2026-12-31 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `680c532f0d91` · [字段定义](../../DATASET.md)*
