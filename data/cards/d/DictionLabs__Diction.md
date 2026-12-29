# DictionLabs/Diction

⭐ 270 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/DictionLabs/Diction) · [官网](https://diction.one) · 组织维护

**为 Diction 语音键盘提供自托管语音转写与 AI 清理的服务器**

本仓库是 Diction iPhone 语音键盘的自托管网关服务器：接收手机传来的语音流并加密传输，调用 Parakeet 或 Whisper 等语音模型转写，边说边流式出字；可将文本交给用户选择的 AI 模型做口头编辑、Polish 一键修文与 AI 对话。以 Docker Compose 部署，CPU 运行无需 GPU，通过二维码与 iPhone 配对，对外暴露 OpenAI 转写 API，并附 Raccoon 去口语词模型（16 语言、非商业免费）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker Compose 部署，CPU 即可运行，约 3 GB 内存
- 语音流式转写，边说边出字，支持 Parakeet/Whisper 模型
- 接入 Ollama 或 OpenAI 兼容模型做整理、Polish 与 AI 聊天
- Raccoon 转写清理模型：去除口头语、修正标点，444 MB 无需 GPU

## 适用场景

- 在家用服务器/NAS 上自托管语音输入，替代云端听写
- iPhone 任意应用内用语音快速输入和编辑文字
- 内网或 Tailscale 环境下保证语音数据不出自建服务器

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L39: **This repo is the part you run yourself.** It's a small server, the Diction gateway, that sits between the keyboar
> L44:     gateway -- "audio" --> speech["🎙️ Speech model<br>Parakeet, Whisper…"]
> L134: - **Let AI tidy your words.** Plug in Ollama or any OpenAI-compatible model, and filler words go, punctuation land

## 星数曲线

```mermaid
xychart-beta
    title "DictionLabs/Diction 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 267 --> 271
    line [268, 269, 270, 270]
```

2026-12-24 268 → 2026-12-29 270（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1b6034b92144` · [字段定义](../../DATASET.md)*
