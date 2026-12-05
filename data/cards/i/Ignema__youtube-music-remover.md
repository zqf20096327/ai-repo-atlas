# Ignema/youtube-music-remover

⭐ 79 · Kotlin · MIT · 推送 2026-11-07 · [GitHub](https://github.com/Ignema/youtube-music-remover) · [官网](https://f-droid.org/packages/com.musicremover.app/) · 个人维护

**从视频/音频中分离并去除背景音乐、保留人声的工具**

Murem 通过 AI 人声分离模型（MDX-NET、RoFormer 等）从视频或音频文件中移除背景音乐并保留人声与对白，输入支持 yt-dlp 覆盖的 YouTube、Instagram、TikTok 等 1000+ 站点链接及本地文件。提供四种形态：Android 应用（可在手机上用 ONNX Runtime 完全离线处理）、PC 服务器（FastAPI + WebSocket 任务接口）、Gradio Web UI 和 Jupyter notebook。Android 端含处理队列、波形播放器、cookies 管理等功能；服务器端可用 Docker 运行，GPU 可选加速。声明仅用于教育和个人用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android 端三种处理模式：手机内 ONNX 离线、Termux 本地服务器、PC 服务器（可用 GPU）
- 内置 yt-dlp 支持粘贴多个链接、导入 .txt 及本地音视频文件
- 提供 REST API 与 WebSocket 的任务处理接口，含批量处理与取消
- 服务器端支持任意 audio-separator 模型与 RoFormer 模型

## 适用场景

- 从 YouTube 等平台视频链接中去除背景音乐只留人声
- 在手机上离线处理本地音视频文件
- 用 PC 服务器配合 GPU 批量处理大量链接

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L10: Remove the background music from any video or audio file and keep the voices and dialogue.
> L12: Murem uses AI vocal separation. It takes links from YouTube, Instagram, TikTok, Vimeo and 1000+ other sites through

## 星数曲线

```mermaid
xychart-beta
    title "Ignema/youtube-music-remover 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-30", "2026-12-05"]
    y-axis "stars" 74 --> 80
    line [75, 76, 77, 78, 79, 79]
```

2026-11-02 75 → 2026-12-05 79（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `58efd1b49343` · [字段定义](../../DATASET.md)*
