# ColinGPT9/Grand-Theft-Auto-6-Clips-Kitty-Plugin

⭐ 72 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ColinGPT9/Grand-Theft-Auto-6-Clips-Kitty-Plugin) · 个人维护

**GTA 直播流高光片段检测的 Clips Kitty 插件**

面向 Clips Kitty 桌面应用的 GTA V/VI 直播高光检测插件：读取主播转录文本并结合画面与声音变化，挑选追逐、事故、任务胜利、角色扮演等时刻，生成带前情与反应的垂直片段，并用本地 AI 模型复核挑选结果和建议对话。通过 Clips Kitty Marketplace 安装，仅支持 Gaming/Reaction 模式，无网络访问，渲染与发布由主应用完成。GTA VI 实机玩法未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于转录文本与画面/声音变化检测 GTA 高光时刻（追逐、事故、任务、角色扮演等）
- 复用 Clips Kitty 内经 Ollama 的本地模型复核挑选并建议对话，无本地模型时退回内置规则
- 插件仅读取视频与转录，无网络访问；渲染、导出与发布由 Clips Kitty 完成
- 提供 min_score、lead_in、enabled_categories 等可调参数及挑选报告

## 适用场景

- 从 GTA 直播 VOD 自动生成短视频高光片段
- 发布到 Twitch、YouTube Shorts、TikTok、Instagram Reels 的素材筛选
- 为直播录像附加字幕、布局与剪辑流程

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Finds the best moments in your GTA 6 (and GTA 5) streams and turns them into
> L53: - **AI model:** nothing extra. The plugin uses the local AI model you already
> L72: The plugin reads what you say on stream (the transcript Clips Kitty makes) and

## 星数曲线

```mermaid
xychart-beta
    title "ColinGPT9/Grand-Theft-Auto-6-Clips-Kitty-Plugin 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 44 --> 74
    line [46, 51, 56, 58, 63, 65, 67, 68, 69, 70, 72, 71, 72, 71, 72, 72]
```

2026-11-23 46 → 2026-12-23 72（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bfb7f05f5a79` · [字段定义](../../DATASET.md)*
