# ptduy14/movie-web

⭐ 24 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ptduy14/movie-web) · [官网](https://movie-web-seven-beta.vercel.app) · 个人维护

**面向影迷的 Next.js 流媒体站，AI 自动翻译影片简介**

基于 Next.js 14 App Router 的电影流媒体 Web 应用：内嵌 hls.js 播放器、Firebase Auth 登录、Firestore 存收藏/评论/通知、跨设备观看进度同步、全文搜索与分类浏览。AI 部分为一条翻译管线：在 Vercel Cron 定时任务中调用 Groq API（Llama 3.3 70B）批量翻译目录中缺少官方译名的影片标题与简介，可用 CRON_SECRET 授权并可选启用。本地运行需自备 Firebase 项目、TMDB token 与影片内容 API。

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

- Groq + Llama 3.3 70B 的定时批量翻译管线，填充无官方译名的影片信息
- hls.js 内嵌播放、多线路回退与跨设备观看进度同步
- Firebase Auth/Firestore 支撑的收藏、评论、通知与个性化
- next-intl 实现多语言路由与本地化格式

## 适用场景

- 自建多语言电影/剧集点播站点
- 为无官方译名的影片目录自动补齐本地化标题与简介
- 跨设备续看与个人片单管理

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L30: **MovieX** is a full-featured, production-ready movie streaming web app built with **Next.js 14 (App Router)**. It 
> L35: - 🤖 **AI-driven internationalization** — uses the **Groq LLM API** (Llama 3.3 70B) inside a Vercel Cron job to batc
> L70: - **Automated batch translation** of new movie metadata via **Groq + Llama 3.3 70B**

## 星数曲线

```mermaid
xychart-beta
    title "ptduy14/movie-web 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `765a69b63201` · [字段定义](../../DATASET.md)*
