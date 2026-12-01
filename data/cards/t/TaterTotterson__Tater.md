# TaterTotterson/Tater

⭐ 47 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/TaterTotterson/Tater) · [官网](https://taterassistant.com) · 个人维护

**本地自托管的语音/智能家居 AI 助手平台，替代云端语音助手**

本地优先的 AI 助手平台，可通过内置 llama.cpp 引擎加载 GGUF 模型或连接 OpenAI 兼容 API。覆盖语音对话、视觉、记忆、自动化、智能家居控制等场景，支持多类语音卫星硬件（VoicePE、Satellite1、Echo 等）及 Discord/Home Assistant/HomeKit/Matrix/Telegram 等门户。提供 macOS 安装包、Unraid、Home Assistant 插件、树莓派镜像、Docker 与源码多种安装方式，按 CPU/macOS/NVIDIA/ROCm/Jetson 等配置档运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 llama.cpp 引擎加载本地 GGUF 模型，或连接 OpenAI 兼容服务器
- 支持 VoicePE/Satellite1/ESP32-S3-BOX/Echo 等语音卫星硬件与固件
- 提供 macOS 应用、Docker、Home Assistant 插件、树莓派镜像等安装途径
- 按硬件提供 CPU/NVIDIA/AMD ROCm/Jetson/Edge 等运行配置档

## 适用场景

- 在自有硬件上运行语音助手并控制智能家居
- 通过 Home Assistant 或 HomeKit 集成语音入口
- 用语音卫星设备在多房间部署本地助手

## 场景标签

`AI 助手` `语音 Agent` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L12: **Tater** is a local-first AI platform that can run local models through **llama.cpp**, or connect to remote OpenAI
> L80: # Installation
> L246: The setup menu asks which runtime fits your system, creates `.venv`, installs dependencies, and saves the selected

## 星数曲线

```mermaid
xychart-beta
    title "TaterTotterson/Tater 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-21", "2026-11-23", "2026-12-01"]
    y-axis "stars" 42 --> 48
    line [44, 43, 44, 45, 46, 47, 47]
```

2026-10-29 44 → 2026-12-01 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `bef5bd2c3271` · [字段定义](../../DATASET.md)*
