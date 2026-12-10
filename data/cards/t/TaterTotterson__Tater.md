# TaterTotterson/Tater

⭐ 49 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/TaterTotterson/Tater) · [官网](https://taterassistant.com) · 个人维护

**本地自托管的 Siri/Alexa 替代语音助手，语音/智能家居/自动化一体化**

本地优先的 AI 助手平台：通过内置 llama.cpp 引擎加载 GGUF 模型，或连接 OpenAI 兼容 API 与 llama.cpp 服务器；语音链路覆盖 STT/TTS/唤醒词，支持 VoicePE、Satellite1、ESP32-S3-BOX 等语音卫星硬件及解锁的 Amazon Echo 设备；提供 Discord、Home Assistant、HomeKit、IRC、Matrix、Telegram 等门户接入。安装途径包括 macOS 安装包、Unraid 应用商店、HA add-on、Docker 镜像（含 NVIDIA 镜像）与本地脚本安装，WebUI 默认监听 8501 端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 llama.cpp 引擎直接加载 GGUF 模型，或接 OpenAI 兼容本地服务器
- 支持多款语音卫星固件（VoicePE/Satellite1/S3Box/ReSpeaker/Echo 等）
- 提供 macOS 安装包、Docker（含 NVIDIA 镜像）、Unraid、HA add-on、树莓派镜像多种安装方式
- 门户覆盖 Discord/Home Assistant/HomeKit/IRC/Matrix/Telegram 等

## 适用场景

- 在自有硬件上搭建不依赖云端的语音助手
- 通过语音控制 Home Assistant 智能家居设备
- 在 Discord/Matrix/Telegram 群组中部署助手机器人
- 用树莓派+Satellite1 HAT 做全屋语音终端

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: **Tater** is a local-first AI platform that can run local models through **llama.cpp**, or connect to remote OpenAI
> L81: > **Model note:** Tater is designed around local models and local OpenAI-compatible servers such as Ollama, LM Stud

## 星数曲线

```mermaid
xychart-beta
    title "TaterTotterson/Tater 星数(近 7 点)"
    x-axis ["2026-11-11", "2026-11-18", "2026-11-21", "2026-11-23", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 43 --> 50
    line [44, 45, 46, 47, 48, 49, 49]
```

2026-11-11 44 → 2026-12-10 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cd8bbeda8e5f` · [字段定义](../../DATASET.md)*
