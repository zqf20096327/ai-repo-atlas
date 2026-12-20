# Yin-Hongwei/music-website

⭐ 6,785 · Vue · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/Yin-Hongwei/music-website) · 个人维护 · 中文 README

**给音乐网站使用者的全栈音乐平台，含 AI 作曲工坊**

基于 Vue 3 + Spring Boot + MyBatis + MySQL 的全栈音乐网站，含前台 Web 客户端与后台管理端，功能覆盖用户登录注册、歌单/歌手展示、搜索、评论、播放器与后台审核管理。AI 部分为「AI 工坊」：通过多轮对话写词并设定时长/曲风/人声/音色，调用自部署的 ACE-Step 生成歌曲，支持试听、下载与生成历史；对话/作词可接 Ollama 或任意 OpenAI 兼容 LLM（如 DeepSeek）。AI 服务为可选，不配置不影响其它功能；项目采用 CC BY-NC 4.0 许可，禁止商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 工坊多轮对话作词，设定时长/曲风/人声/音色后生成歌曲
- 对话/作词支持 Ollama 或任意 OpenAI 兼容 LLM，音频生成依赖自部署 ACE-Step 1.5
- 前台客户端 + 后台管理端双端（Vue 3），Docker Compose 一键编排部署
- AI 广场公开作品浏览与在线试听

## 适用场景

- 搭建一个包含歌单、歌手、播放器、评论功能的音乐网站
- 在网站内通过对话写词并生成 AI 歌曲，供他人试听下载
- 用后台管理端审核用户、歌曲与 AI 作品

## 场景标签

 · 领域:Web应用/音乐与AI创作

## 证据(README 行号)

> L30: 本音乐网站的客户端和管理端使用 **Vue** 框架来实现，服务端使用 **Spring Boot + MyBatis** 来实现，数据库使用了 **MySQL**。项目内置 **AI 音乐创作**：前台「AI 工坊」通过多轮对话
> L69: |**AI 工坊**|多轮对话作词、风格设定（时长/曲风/人声/音色）、AI 作曲、试听与下载、生成历史|
> L79: |**AI**|Ollama 或任意 OpenAI 兼容 LLM（对话/作词）· ACE-Step 1.5（音频生成，需本地自部署）|

## 星数曲线

```mermaid
xychart-beta
    title "Yin-Hongwei/music-website 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20"]
    y-axis "stars" 6779 --> 6786
    line [6780, 6782, 6783, 6785, 6785]
```

2026-12-12 6,780 → 2026-12-20 6,785（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ffe95fb325f4` · [字段定义](../../DATASET.md)*
