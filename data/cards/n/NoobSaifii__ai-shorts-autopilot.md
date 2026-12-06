# NoobSaifii/ai-shorts-autopilot

⭐ 3 · Python · MIT · 推送 2026-10-27 · [GitHub](https://github.com/NoobSaifii/ai-shorts-autopilot) · [官网](https://www.youtube.com/@BladeArchives1) · 个人维护 · 中文 README

**全自动无人出镜短视频工厂：脚本到多平台上传全自动**

Python 编写的短视频自动化流水线：Gemini 生成脚本、Kokoro 神经 TTS 配音、Cloudflare Workers AI（FLUX.1）生成图像、FFmpeg 剪辑渲染，自动上传至 YouTube Shorts、Instagram 与 Facebook Reels。通过 GitHub Actions 与 cron-job.org 定时触发 24/7 运行，各服务使用免费额度。支持 Excel/Google Sheets 主题队列、SQLite 断点续渲、11 个示例频道的提示词模板与本地 FastAPI 数据看板。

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

- 脚本生成支持 Gemini 密钥轮换及可选 Claude/OpenAI 兼容回退
- Kokoro v1.0 CPU 免费 TTS，faster-whisper 词级对齐字幕
- 多 worker 轮换的 Cloudflare 图像生成并自动跳过超额额度
- SQLite 断点续渲与 GitHub Secrets 加密密钥管理

## 适用场景

- 每天自动运营多个无人出镜短视频频道
- 从主题清单批量生成配音配图的历史/科普短片
- 零月费在 GitHub Actions 上定时发布多平台内容

## 场景标签

`图像生成` `语音合成` `视频生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L4: Topic → script → voice → AI images → cinematic edit → captions → upload to YouTube Shorts, Instagram Reels & Faceboo
> L65: |🧠 **AI script writer**|Gemini (free) with automatic key rotation, plus optional Claude / OpenAI-compatible fallbac
> L72: |📤 **Multi-platform upload**|YouTube Shorts (official API), Instagram Reels & Facebook Reels (Graph API), TikTok (o

## 星数曲线

```mermaid
xychart-beta
    title "NoobSaifii/ai-shorts-autopilot 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ead436139bc7` · [字段定义](../../DATASET.md)*
