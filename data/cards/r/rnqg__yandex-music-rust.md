# rnqg/yandex-music-rust

⭐ 13 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/rnqg/yandex-music-rust) · 个人维护

**非官方 Yandex Music 桌面播放器，带节奏混音与本地音轨分离**

用 Rust 和 Slint 编写的非官方 Yandex Music 播放器，覆盖 Windows/macOS/Linux 三平台，提供播放队列、收藏、10 段均衡器、歌词同步、迷你播放器、Discord 状态与 FLAC 下载等基础功能。特色机制包括：AutoMix 混音（默认 Standard 无需模型；Studio 模式首次启用时下载 Beat This!、HTDemucs、YAMNet、Open-Unmix 共约 441MB，在设备端完成节拍分析与声乐/贝斯/鼓分离）、反审查曲目目录（2,619 首歌，四个来源）、以及可定制的"我的波浪"推荐流。完整播放需要 Yandex Plus 订阅，登录通过 ya.ru/device 设备码验证完成。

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

- AutoMix Studio 在本地下载约 441MB 模型（Beat This!/HTDemucs/YAMNet/Open-Unmix）做节奏匹配混音与音轨分离
- 反审查目录收录 2,619 首歌、四个来源，恢复被隐藏的原始曲目
- 10 段均衡器（频率/增益/Q 值可调）与歌词时间轴同步
- Ctrl/⌘+K 快速搜索菜单、迷你置顶播放器、Discord 状态集成

## 适用场景

- 在 Windows/macOS/Linux 桌面听 Yandex Music，不依赖官方客户端
- 歌曲之间做 BPM 匹配的平滑混音过渡
- 恢复被平台隐藏的 18+ 曲目并显示原文歌词
- 离线下载 FLAC 格式曲目并管理本地收藏

## 场景标签

 · 领域:音频/媒体播放

## 证据(README 行号)

> L3:  Яндекс Музыка Rust. Независимый плеер для Windows, macOS и Linux.
> L43: **AutoMix Studio** включается отдельно. При первом включении плеер загружает Beat This!, HTDemucs, YAMNet и Open-Un

## 星数曲线

```mermaid
xychart-beta
    title "rnqg/yandex-music-rust 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 5 --> 14
    line [6, 7, 8, 9, 11, 13, 13]
```

2026-12-16 6 → 2026-12-29 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b7eb56b98498` · [字段定义](../../DATASET.md)*
