# rnqg/yandex-music-rust

⭐ 14 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/rnqg/yandex-music-rust) · 个人维护

**第三方 Yandex Music 桌面播放器，支持本地 AI 混音与歌词**

用 Rust 编写的非官方 Yandex Music 跨平台桌面播放器，覆盖 Windows/macOS/Linux。核心功能：AutoMix 自动混音（Standard 无模型；Studio 下载 Beat This!、HTDemucs、YAMNet、Open-Unmix 等约 441 MB 模型在设备端做节奏分析与人声/贝斯/鼓分离）、反审查曲目目录（2,619 首、四来源）、歌词时间轴、'我的波浪'推荐流、十段均衡器、迷你播放器与快捷搜索。登录走设备码，完整曲目需 Yandex Plus；macOS 构建本地签名需手动放行。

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

- AutoMix Studio 下载约 441 MB 模型在设备端完成混音与人声/贝斯/鼓分离
- 反审查目录从四个来源恢复被隐藏曲目，默认开启
- 变速 0.75×–2× 且保持音高，支持 FLAC 下载
- 提供 Windows ZIP/EXE、macOS DMG、Linux AppImage 三类安装包

## 适用场景

- 在 Linux/macOS 上收听 Yandex Music 并管理下载
- 歌单之间做节奏对齐的平滑过渡混音
- 恢复被平台隐藏的原始曲目与歌词

## 场景标签

 · 领域:音频/媒体播放

## 证据(README 行号)

> L15: Независимый плеер для **Windows, macOS и Linux**. Сводит треки в такт, ищет оригинальные записи и тексты, позволяет
> L51: **AutoMix Studio** включается отдельно. При первом включении плеер загружает Beat This!, HTDemucs, YAMNet и Open-Un
> L202: Независимый некоммерческий проект. Яндекс Музыка и её товарные знаки принадлежат правообладателям.

## 星数曲线

```mermaid
xychart-beta
    title "rnqg/yandex-music-rust 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 15
    line [6, 7, 8, 9, 11, 13, 14, 14]
```

2026-12-16 6 → 2027-01-02 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `46b0b6d564e8` · [字段定义](../../DATASET.md)*
