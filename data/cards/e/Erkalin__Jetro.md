# Erkalin/Jetro

⭐ 12 · TypeScript · MIT · 推送 2026-09-24 · [GitHub](https://github.com/Erkalin/Jetro) · 个人维护

**Windows 下载管理器：分段引擎下载加 yt-dlp 视频音频下载**

基于 Electron + React 的 Windows 下载管理器，提供 1–32 并行连接的分段下载引擎、速度限制、自动重试、最多 200 部分的批量下载、队列与定时调度（完成后可执行睡眠/关机等电源动作）。内置 yt-dlp + ffmpeg + quickjs，支持从 YouTube、TikTok 等 1000+ 平台下载视频/音频，含画质/音质选择、字幕嵌入、播放列表（前 50 项）、cookies 登录。附带 Chromium 浏览器扩展通过 jetro:// 协议发送链接，支持 HTTP/SOCKS 代理、27 主题与 40 种界面语言。提供便携版与安装版可执行文件，开发需 Node.js 20+ 与 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分段引擎：每文件 1–32 并行 Range 连接，支持断点续传与全局令牌桶限速
- 内置 yt-dlp + ffmpeg + quickjs，无需单独安装即可从 1000+ 平台下载视频/音频
- 队列调度与完成电源动作（睡眠/休眠/关机/重启）
- Chromium MV3 浏览器扩展经 jetro:// 协议发送链接至应用

## 适用场景

- 在 Windows 上替代浏览器直接下载大文件并管理下载队列
- 粘贴社交平台链接下载视频、音频或播放列表
- 定时批量下载并在完成后自动关机
- 通过浏览器右键菜单把链接发送到下载管理器

## 场景标签

 · 领域:工具/下载管理

## 证据(README 行号)

> L3:  A modern and professional download manager for Windows with a segmented multi-connection
> L151: Powered by the bundled `yt-dlp` + `ffmpeg`, with `quickjs` for player challenges.
> L187: > 🔴 English and Persian are human-translated; the other 38 languages are AI-translated — please report mistakes vi

## 星数曲线

```mermaid
xychart-beta
    title "Erkalin/Jetro 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-10-24", "2026-12-02", "2026-12-10"]
    y-axis "stars" 6 --> 13
    line [7, 8, 12, 12]
```

2026-10-18 7 → 2026-12-10 12（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `b00140bee7f2` · [字段定义](../../DATASET.md)*
