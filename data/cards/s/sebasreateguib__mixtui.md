# sebasreateguib/mixtui

⭐ 12 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sebasreateguib/mixtui) · 个人维护

**macOS 终端音乐播放器：管理 Apple Music/YouTube/电台并带 AI DJ 选歌**

用 Go 编写的 macOS 终端播放器，依赖系统 Music 应用（经 AppleScript 控制），提供三种模式：浏览与播放 Apple Music 曲库、在终端内搜索并观看最高 1080p 的 YouTube 视频（Kitty 图形协议）、收听 Radio Browser 的全球电台。可视化效果经 cava 读取系统音频驱动。Super DJ 功能通过本机已登录的 Claude Code 或 Codex CLI，根据对话请求从用户自有曲库中生成歌单。在 Ghostty 与 Kitty 下功能完整，安装需 Go 1.24+ 源码构建。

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

- Apple Music 曲库浏览、Up Next 队列管理与断点续播
- YouTube 视频在终端内渲染（Ghostty/Kitty，最高 1080p）
- Super DJ 用本地 Claude Code/Codex 从自有曲库生成歌单
- cava 驱动的 9 种可视化样式与多主题

## 适用场景

- 在终端里统一控制 Apple Music、YouTube 和网络电台
- 用对话让 AI 从自己的曲库中挑歌组一套歌单
- 边听歌边看可视化效果和同步歌词

## 场景标签

 · 领域:桌面工具/音乐播放

## 证据(README 行号)

> L7: A terminal player for macOS, built with Go, with three modes: **Apple Music**, to browse your library and control pl
> L120: - **Uses the AI you already have** — Claude Code or Codex, with your own account and no API key. It asks which one
> L134: - **macOS** with the **Music** app (controlled through AppleScript). There is no version for Linux or Windows

## 星数曲线

```mermaid
xychart-beta
    title "sebasreateguib/mixtui 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-20 11 → 2026-12-23 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6e0376f78f49` · [字段定义](../../DATASET.md)*
