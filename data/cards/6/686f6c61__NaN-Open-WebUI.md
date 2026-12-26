# 686f6c61/NaN-Open-WebUI

⭐ 41 · HTML · MIT · 推送 2026-12-22 · [GitHub](https://github.com/686f6c61/NaN-Open-WebUI) · 个人维护

**预配置接入 NaN API 的自托管 Docker 版 ChatGPT 式聊天界面**

将 Open WebUI 预配置后打包为 Docker 镜像，接入 NaN 的 OpenAI 兼容 API：填入 API key 即可使用其聊天模型、whisper 语音转写、kokoro 语音合成、qwen3-embedding 与 rerank 的 RAG、图像生成与编辑。支持 SearXNG 自托管联网搜索、浏览器端代码解释器、含 39 个 skill 的隔离终端容器（生成 Office/PDF/视频等）、多用户与角色管理、备份恢复脚本。依赖 Docker/Docker Compose 与 NaN API key；消费与计费聚合在单一 key 上，无法按用户归属。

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

- Docker Compose 一条命令部署，镜像发布于 GHCR（amd64/arm64）
- 集成 NaN 模型目录：聊天/视觉、whisper 转写、kokoro TTS、embeddings、rerank、图像生成与编辑
- SearXNG 自托管联网搜索无需额外 API key
- 39 个终端 skill 在隔离容器中生成 Word/PPT/Excel/PDF/网页/视频

## 适用场景

- 团队或社区自托管一个多用户聊天界面，数据留在本机
- 用一套界面同时使用聊天、语音、图像与文档 RAG
- 让模型在隔离容器里生成文档、网页等文件

## 场景标签

`聊天机器人` `图像生成` `语音合成` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L20: Una interfaz web tipo ChatGPT (Open WebUI)
> L21: ya conectada a la API de NaN. Self-hosted, en Docker, con tu
> L47: - **Open WebUI** (la UI self-hosted de referencia) preconfigurada para NaN, publicada
> L53:  `whisper` (audio -> texto), `kokoro` (texto -> voz), `qwen3-embedding` (embeddings),

## 星数曲线

```mermaid
xychart-beta
    title "686f6c61/NaN-Open-WebUI 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-21", "2026-12-26"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-11-27 40 → 2026-12-26 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `8471fe468365` · [字段定义](../../DATASET.md)*
