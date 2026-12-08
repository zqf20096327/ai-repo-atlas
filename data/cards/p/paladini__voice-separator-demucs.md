# paladini/voice-separator-demucs

⭐ 42 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/paladini/voice-separator-demucs) · [官网](https://hub.docker.com/r/paladini/voice-separator) · 个人维护

**自托管 Web 应用：从音乐中分离人声与乐器**

基于 Demucs 模型的自托管音频分离应用，提供 Web 界面上传音频或粘贴 YouTube 链接，分离出人声、鼓、贝斯与其他乐器音轨。后端为 FastAPI + PyTorch + Demucs，音频处理依赖 FFmpeg，支持 MP3/WAV/FLAC/M4A/AAC 格式，可在四种 Demucs 模型间选择（默认 CPU 优化的 MDX Extra Q）。通过 Docker 镜像（CPU/GPU 两个变体）或 Python 源码部署，端口 7860。声明仅供个人与教育用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持人声、鼓、贝斯、其他乐器四轨分离
- 提供 Docker Hub/GHCR 的 CPU 与 NVIDIA GPU 镜像及 docker-compose 部署
- 四种 Demucs 模型可选，默认 CPU 优化模型
- 支持 YouTube 链接直接下载并分离（≤10 分钟）

## 适用场景

- 制作卡拉 OK 伴奏或纯人声音轨
- 从歌曲中提取鼓、贝斯等单独乐器音轨
- 在 NAS/homelab 上自托管处理本地音频文件

## 场景标签

 · 领域:音频处理/多媒体工具

## 证据(README 行号)

> L8: A simple and efficient self-hosted web application to separate audio elements (vocals, drums, bass, other instrument
> L164: This application uses **Demucs**, an AI model developed by Facebook/Meta AI specifically for music source separati
> L167: - **Backend:** FastAPI + PyTorch + Demucs

## 星数曲线

```mermaid
xychart-beta
    title "paladini/voice-separator-demucs 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-05", "2026-12-08"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-11-08 41 → 2026-12-08 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `c3ebdd3dd179` · [字段定义](../../DATASET.md)*
