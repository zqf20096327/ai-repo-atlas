# VanoPeradze/cutroom

⭐ 38 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/VanoPeradze/cutroom) · [官网](https://cutroom-studio.expo.app) · 个人维护 · 中文 README

**本地优先视频剪辑器：创作者可手剪或用 AI 生成初剪草案**

面向 YouTube、Shorts、Reels 创作者的免费本地视频剪辑工具，基于 Python、JavaScript 与 FFmpeg 构建，在浏览器中操作。提供六个工作区（媒体、剪辑、布局、音频、字幕、输出），支持 A/B 双轨独立时间线、绿幕、稳定化、LUT 调色与本地 MP4 导出（720p-4K，最高 60FPS，无水印）。AI 为可选功能：本地模型做语音转录与剪辑草案，也可选 Groq 等云服务商。项目处于 Beta 阶段，Windows/macOS 提供源码型 ZIP，Linux 仅源码运行。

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

- 六个工作区共享播放器与时间线，支持 A/B 双轨独立剪辑与轨道锁定
- AI 可选：手动剪辑无需模型、API key 或账号，草案需确认后才替换时间线
- 本地转录与剪辑规划，帧数据不离开本机；云端转录仅发送音频不发送视频帧
- 支持 SRT/VTT 字幕导入、chroma key、本地稳定化副本与 .cube LUT

## 适用场景

- 剪辑摄像头+屏幕双录制的教程或游戏视频并输出 Shorts/Reels
- 离线环境下用本地模型生成转录与初剪草案再手动修改
- 制作无水印的本地 MP4 导出，多分辨率多画幅

## 场景标签

`图像视频处理` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  A free, local-first video editor for YouTube, Shorts and Reels.
> L38: - **AI is optional.** Manual editing needs no AI model, API key or account.

## 星数曲线

```mermaid
xychart-beta
    title "VanoPeradze/cutroom 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-11-29", "2026-12-12", "2026-12-17", "2026-12-19"]
    y-axis "stars" 33 --> 39
    line [34, 35, 36, 37, 38, 38]
```

2026-11-20 34 → 2026-12-19 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b18f57ac50be` · [字段定义](../../DATASET.md)*
