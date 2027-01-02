# VanoPeradze/cutroom

⭐ 38 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/VanoPeradze/cutroom) · [官网](https://cutroom-studio.expo.app) · 个人维护

**本地优先的视频剪辑器：录制素材剪成 YouTube/Shorts/Reels**

开源的本地视频编辑应用，支持导入多路录制素材，提供时间线分割、双机位画面布局（16:9/9:16）、逐轨音频控制、字幕编辑与 MP4 导出（至 4K/60fps）。剪辑全程本地完成，无需账号、AI 模型或 API key；可选启用 AI：本地语音模型做转录与口播片段挑选，或用 Groq key 在线转录并生成草稿建议。以 ZIP 分发（Windows/Mac），Linux 从源码运行，界面在浏览器中打开，项目存储在本机。当前为 2.3 Beta。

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

- 手动剪辑与 MP4 导出无需账号、AI 模型或 API key
- 三档 AI 模式：手动 / 本地模型 / 在线 Groq key
- 双机位独立时间线布局与逐轨音频控制
- 字幕支持手写及导入 SRT/WebVTT

## 适用场景

- 把录屏或拍摄素材剪成 YouTube 视频或竖屏 Shorts
- 断网环境下本地完成剪辑、配音轨与导出
- 用语音识别从口播录制中挑选片段生成草稿时间线
- 给视频写字幕或导入现成 SRT/WebVTT

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L23: **CUTROOM is free and open source.** Manual editing and MP4 export work without an account, an AI model or an API k
> L59: |**Manual**|Just the editor|Cut, mix, caption and export locally.|
> L60: |**On my computer**|Separate speech model downloads and a local engine for Story AI|Transcription and draft suggest

## 星数曲线

```mermaid
xychart-beta
    title "VanoPeradze/cutroom 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-17", "2027-01-02"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-12-04 36 → 2027-01-02 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `35346e770303` · [字段定义](../../DATASET.md)*
