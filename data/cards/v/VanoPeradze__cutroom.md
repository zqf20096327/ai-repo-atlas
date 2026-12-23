# VanoPeradze/cutroom

⭐ 38 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/VanoPeradze/cutroom) · [官网](https://cutroom-studio.expo.app) · 个人维护

**面向创作者的本地优先视频剪辑器，AI 可选起草初剪**

针对 YouTube、Shorts、Reels 创作者的免费本地视频剪辑工具：六个工作区（媒体、剪辑、布局、音频、字幕、输出）覆盖录制切割、A/B 双轨独立时间线、绿幕、稳定、字幕导入（SRT/VTT）与 720p–4K/60FPS 本地 MP4 导出，无水印。AI 为可选项：本地或云（Groq 等）转录与剪辑建议，需用户确认 Apply new AI draft 才覆盖手动时间线。Beta 阶段，Windows/macOS 提供 ZIP，Linux 仅源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 六个工作区共享同一播放器与时间线，支持 A/B 双轨独立剪辑与锁定
- 可选 AI：本地模型转录并提出剪辑草稿，帧数据不离开本机
- 绿幕、稳定、自定义 .cube LUT、缩放关键帧与音轨混音器
- 本地 MP4 导出 720p–4K、最高 60FPS，无水印

## 适用场景

- 把摄像机加屏幕双路录制剪成 Shorts 或 Reels
- 离线给视频加字幕并修正 AI 转录文本
- 手动剪辑，或让 AI 先出初剪再由自己调整

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3:  A free, local-first video editor for YouTube, Shorts and Reels.
> L11:  AI is optional
> L38: - **AI is optional.** Manual editing needs no AI model, API key or account.

## 星数曲线

```mermaid
xychart-beta
    title "VanoPeradze/cutroom 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-29", "2026-12-12", "2026-12-17", "2026-12-23"]
    y-axis "stars" 33 --> 39
    line [34, 35, 36, 37, 38, 38]
```

2026-11-24 34 → 2026-12-23 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `889ffc695c48` · [字段定义](../../DATASET.md)*
