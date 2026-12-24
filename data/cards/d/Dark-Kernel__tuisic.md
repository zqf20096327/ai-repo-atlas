# Dark-Kernel/tuisic

⭐ 76 · C++ · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Dark-Kernel/tuisic) · [官网](https://dark-kernel.github.io/tuisic/) · 个人维护

**终端里的在线音乐播放器，支持 MCP AI 接入**

基于 C++ 与 FTXUI 的终端音乐流媒体应用，从 JioSaavn、SoundCloud、LastFM、YouTube 等平台搜索并播放歌曲，通过 mpv 播放、yt-dlp 下载。功能含 Vim 按键、播放列表、收藏、歌词、Cava 可视化、MPRIS/Discord Rich Presence、后台守护模式与本地音乐库播放。AI 相关：内置 MCP 服务器（BETA），可在 opencode 等 AI 客户端中配置以控制播放。安装途径包括 releases、AUR 包与各平台源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- TUI 内搜索并播放多个在线音源（JioSaavn/SoundCloud/YouTube 等）
- MCP 服务器模式（--mcp-server）供 AI 客户端接入（BETA）
- Vim motions、播放列表、歌词、Cava 可视化与 MPRIS/Discord 集成
- 后台守护模式与本地音乐库播放

## 适用场景

- 不想开浏览器、在终端里搜歌听歌
- 通过 MCP 让 AI 客户端代为搜索和控制播放
- 在 Linux/macOS 桌面集成媒体键与 Now Playing 控件

## 场景标签

 · 领域:多媒体/桌面工具

## 证据(README 行号)

> L3: TUI Online Music Streaming application with MCP support
> L21: - Support for AI Integration via MCP (BETA)

## 星数曲线

```mermaid
xychart-beta
    title "Dark-Kernel/tuisic 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-11-25 76 → 2026-12-24 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1449ed21cca2` · [字段定义](../../DATASET.md)*
