# pruthvikannari/CLIPVERSE

⭐ 3 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/pruthvikannari/CLIPVERSE) · [官网](https://project-clipverse.vercel.app) · 组织维护

**给内容创作者把长视频自动切成适合短视频平台发布的片段**

AI 短视频剪辑与自动化平台：读取长视频（播客/访谈/直播/YouTube），用 Whisper 转录、GPT-4o 打分挑选高留存片段，FFmpeg 重构为 9:16 竖屏并烧录动态字幕，再经各平台适配器自动发布到 YouTube Shorts/TikTok/IG Reels/FB Reels。前端为 React 18 + Capacitor 7 的 Android APK，后端运行于 Supabase Free 计划（Auth/Storage/RLS/Edge Functions），Node.js worker 以 Postgres 作业锁实现 24/7 排程。限制包括 50 MB/文件上限与免费计划配额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper 转录 + GPT-4o 高光打分的自动剪辑流水线
- FFmpeg 9:16 智能重构，含说话人检测与人脸跟踪
- 多平台自动发布适配器（YouTube/TikTok/IG/FB Reels）
- 全程运行于 Supabase Free 计划，无需付费附加组件

## 适用场景

- 把播客和访谈批量切成短视频并定时发布
- 媒体团队在统一面板管理多个创作者频道
- 多平台聚合查看各条片段的播放与互动数据

## 场景标签

`语音识别` `图像视频处理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L41: - **🤖 AI Video Clipping**: Automatically detects high-retention segments, emotional peaks, and viral hooks from lon
> L75: |**Video Engine**|FFmpeg (9:16 reframe, SRT burn-in, audio normalisation) + Whisper transcription + GPT-4o highligh
> L18: **CLIPVERSE** is an intelligent, all-in-one AI-powered content clipping and social media automation platform design

## 星数曲线

```mermaid
xychart-beta
    title "pruthvikannari/CLIPVERSE 星数(近 2 点)"
    x-axis ["2026-12-14", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `99737ea4d549` · [字段定义](../../DATASET.md)*
