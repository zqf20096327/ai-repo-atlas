# sebasreateguib/mixtui

⭐ 12 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/sebasreateguib/mixtui) · 个人维护

**macOS 终端播放器，AI DJ 从你的曲库编排歌单**

用 Go 编写的 macOS 终端播放器，三种模式：通过 AppleScript 控制 Music 应用的 Apple Music 模式（曲库浏览、封面、歌词、可视化）、终端内搜索播放 YouTube 视频（最高 1080p，依赖 yt-dlp/ffmpeg）、以及来自 Radio Browser 的全球电台。Super DJ 功能通过本地已登录的 Claude Code 或 Codex，从用户自己的 Apple Music 曲库中选择歌曲生成歌单，AI 仅在用户请求时调用且无工具权限。仅在 macOS 可用，经 Ghostty 与 Kitty 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Apple Music/YouTube/电台三种模式，键位切换
- Super DJ 通过 Claude Code 或 Codex 从本地曲库编排歌单，无需 API key
- cava 驱动的 60fps 音频可视化（九种样式）与真实专辑封面/动画封面
- 歌词来自 LRCLIB，支持同步歌词高亮

## 适用场景

- 在终端里管理并播放本地 Apple Music 曲库
- 让 AI 根据心情或年代从自己的曲库出歌单
- 在 Ghostty/Kitty 里直接看 YouTube 音乐视频
- 收听并收藏全球网络电台

## 场景标签

 · 领域:音乐播放/桌面工具

## 证据(README 行号)

> L7: A terminal player for macOS, built with Go, with three modes: **Apple Music**, to browse your library and control pl
> L129: - **Uses the AI you already have** — Claude Code or Codex, with your own account and no API key. It asks which one
> L144: - **macOS**, whose **Music** app is controlled through AppleScript. There is no version for Linux or Windows. Appl

## 星数曲线

```mermaid
xychart-beta
    title "sebasreateguib/mixtui 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-31"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-20 11 → 2026-12-31 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9328ac019bd7` · [字段定义](../../DATASET.md)*
