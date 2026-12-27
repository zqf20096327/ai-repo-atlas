# yldm-ai/kando

⭐ 135 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/yldm-ai/kando) · [官网](http://kando.yldm.ai/) · 组织维护 · 中文 README

**看目标语言视频学语言：本地转写+AI 翻译双语字幕桌面应用**

Go 编写的桌面应用：粘贴 YouTube/Bilibili 链接或拖入本地视频/音频，用 yt-dlp 下载，在本机以 whisper.cpp 转写语音（内置 Silero 语音活动检测，先定位人声再识别，减少误生成行），再通过 OpenAI 兼容 API 逐行翻译，播放时同屏显示原文与译文。内置浏览器与浏览器扩展可带登录态下载会员视频；任务队列管理下载、转写、翻译、校对与导出，输出原文与双语 SRT。界面支持五种语言，默认简体中文。翻译与校对需自行配置 AI 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机 whisper.cpp 转写，内置 Silero 语音活动检测减少音乐/静音误识别
- OpenAI 兼容 API 逐行翻译，含 12 个预设服务与自定义端点
- 内置浏览器与扩展，带登录态下载 YouTube/Bilibili/TED 等站点视频
- 播放器支持逐句暂停、单句循环、双语字幕与 SRT 导出

## 适用场景

- 看外语影视剧/频道视频，边看双语字幕边学语言
- 给本地视频文件夹批量生成双语字幕
- 用播客和有声书做听力练习（音频同样转写翻译）
- 下载会员视频后配合 Plex/Jellyfin 库使用双语字幕

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L15: Kando is a desktop app for learning a language from videos in that language. Paste a YouTube or Bilibili link, or d
> L29: - Speech is recognized on your computer with whisper.cpp. Kando first finds where people speak, with the Silero voi
> L30: - Lines are translated by EveryAPI by default, or by any OpenAI-compatible chat API: Settings › AI Service has pres

## 星数曲线

```mermaid
xychart-beta
    title "yldm-ai/kando 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 130 --> 136
    line [131, 132, 133, 135, 135]
```

2026-12-18 131 → 2026-12-27 135（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f4a1b7a5c52a` · [字段定义](../../DATASET.md)*
