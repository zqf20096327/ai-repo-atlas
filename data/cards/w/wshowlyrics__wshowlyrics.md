# wshowlyrics/wshowlyrics

⭐ 16 · C · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/wshowlyrics/wshowlyrics) · [官网](https://wshowlyrics.github.io/wshowlyrics/) · 个人维护

**Wayland 桌面歌词悬浮窗：跟随播放显示并翻译歌词**

基于 wlr-layer-shell 的 Wayland 歌词悬浮程序，从 wshowkeys 派生、受 LyricsX 启发。通过 playerctl/MPRIS 自动检测当前播放曲目，优先在本地目录查找歌词文件，缺失时回退到 lrclib.net 在线获取，支持 LRC/LRCX/SRT/VTT 格式与卡拉OK逐字填充模式；另接入 OpenAI、DeepL、Google Gemini、Anthropic Claude 等翻译 API 做歌词翻译，带缓存与目标语言检测跳过机制。提供 AUR、PPA、COPR、NUR 安装包及源码编译路径，支持 systemd 用户服务、系统托盘与 D-Bus 实时偏移控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MPRIS/playerctl 自动检测播放曲目并同步显示歌词
- 本地文件优先、lrclib.net 在线回退的歌词获取
- 多翻译 API 接入（OpenAI/DeepL/Gemini/Claude），带缓存与语言检测
- D-Bus 接口实时调整时间偏移与悬浮窗显隐

## 适用场景

- 在 Sway/Hyprland 等 Wayland 桌面上叠加显示正在播放歌曲的歌词
- 给外语歌词实时显示翻译
- 用卡拉OK模式做逐字跟唱练习

## 场景标签

 · 领域:桌面工具/音乐歌词

## 证据(README 行号)

> L16: A Wayland-based lyrics overlay program. Built on wshowkeys by Drew DeVault (via this fork) and inspired by LyricsX.
> L22: - **MPRIS Integration**: Automatically detects currently playing songs via playerctl (supports all MPRIS-compatible
> L38: - **Translation Support**: Multi-provider API integration for automatic lyrics translation

## 星数曲线

```mermaid
xychart-beta
    title "wshowlyrics/wshowlyrics 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5f861cc135f7` · [字段定义](../../DATASET.md)*
