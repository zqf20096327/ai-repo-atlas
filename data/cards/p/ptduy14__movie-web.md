# ptduy14/movie-web

⭐ 24 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ptduy14/movie-web) · [官网](https://movie-web-seven-beta.vercel.app) · 个人维护

**面向观众的电影流媒体站，AI 自动补全缺失的影片简介翻译**

基于 Next.js 14 (App Router) 的电影流媒体 Web 应用，提供嵌入式 hls.js 播放（含多服务器回退与 Vidsrc 备用源）、Firebase 邮箱认证、收藏/观看历史、跨设备观看进度同步、多语言界面与评论通知。目录来自一个越南语影片 API，TMDB 提供演员与评分等补充信息；当目录缺少官方翻译时，通过 Vercel Cron 定时任务调用 Groq API（Llama 3.3 70B）批量翻译影片元数据。部署于 Vercel，需自备 Firebase、TMDB 密钥及影片内容 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Vercel Cron 定时任务调用 Groq（Llama 3.3 70B）批量翻译影片元数据
- hls.js 嵌入式播放器，多镜像源切换与 Vidsrc 备用源
- Firebase 实现认证、Firestore 收藏/评论与跨设备进度同步
- next-intl 多语言路由与本地化格式

## 适用场景

- 搭建带观看进度同步与收藏功能的影视浏览站点
- 为缺乏官方翻译的影片目录自动补全多语言标题与简介
- 在多语言环境下提供本地化的影视浏览体验

## 场景标签

 · 领域:流媒体/影视内容平台

## 证据(README 行号)

> L27: **MovieX** is a full-featured, production-ready movie streaming web app built with **Next.js 14 (App Router)**. It 
> L32: - 🤖 **AI-driven internationalization** — uses the **Groq LLM API** (Llama 3.3 70B) inside a Vercel Cron job to batc

## 星数曲线

```mermaid
xychart-beta
    title "ptduy14/movie-web 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-28 24 → 2026-12-27 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ed4249712d21` · [字段定义](../../DATASET.md)*
