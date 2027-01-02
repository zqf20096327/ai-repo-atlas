# vttc08/demucs-karaoke-app

⭐ 39 · Python · 推送 2026-12-31 · [GitHub](https://github.com/vttc08/demucs-karaoke-app) · [官网](https://vttc08.github.io/demucs-karaoke-app) · 个人维护 · 中文 README

**自托管家庭卡拉OK应用：本地分离人声并生成逐字对齐歌词**

面向家庭卡拉OK场景的自托管 Web 应用：使用 Demucs 分离歌曲人声、WhisperX 生成逐字对齐歌词，主应用以 Docker Compose 部署，重 ML 依赖解耦为独立服务，可跑在另一台机器上；无 GPU 的低配 Linux 服务器可改用 CPU 版 Spleeter 镜像（不含歌词对齐）。功能含点歌队列、YouTube/Musixmatch 歌词视频下载、字幕编辑与视频裁剪、界面与歌词多语言（含中文）。完全本地运行，无广告与云订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Demucs 人声分离 + WhisperX 逐字歌词对齐
- ML 依赖与主应用解耦，主应用保持轻量
- 无 GPU 环境提供 Spleeter CPU 后端（amd64/arm64）
- 界面与歌词支持英语、中文等多语言

## 适用场景

- 在家用本地设备生成和演唱卡拉OK曲目
- 为没有预制卡拉OK版的外语歌曲自制伴奏
- 低配家用服务器上做纯 CPU 人声分离
- 家庭聚会中多设备点歌与舞台显示

## 场景标签

 · 领域:音视频/家庭娱乐应用

## 证据(README 行号)

> L5: DMKaraoke is a lightweight web application for home karaoke. It uses machine learning to separate vocals and create 
> L198: - **AI/ML karaoke processing**: Remove vocals from songs with Demucs and generate word-by-word karaoke timing with
> L63: The full Demucs service separates vocals and uses WhisperX to align lyrics. You can run it on another computer. An 

## 星数曲线

```mermaid
xychart-beta
    title "vttc08/demucs-karaoke-app 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-15", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 40
    line [34, 35, 36, 37, 38, 39, 39]
```

2026-12-04 34 → 2027-01-02 39（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4483b720a917` · [字段定义](../../DATASET.md)*
