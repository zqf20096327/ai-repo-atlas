# DictionLabs/Diction

⭐ 270 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/DictionLabs/Diction) · [官网](https://diction.one) · 组织维护

**自托管语音转写网关：为 iPhone 语音键盘提供本地语音识别**

Diction 是 iPhone 语音键盘应用，本仓库是其自托管网关部分：在 Docker 中运行一个小型语音服务器，接收 iPhone 键盘发送的音频，流式调用所选语音模型（默认 Parakeet，支持 25 种欧洲语言，可换 Whisper 支持 99 种）返回转写文本，并加密回传。可选接入 Ollama 或 OpenAI 兼容模型做听写清理、Polish 一键润色与 AI 聊天；附带自研 Raccoon 清理模型（CPU 可跑，16 种语言，非商业免费）。无 GPU 要求，约需 3GB 内存与 2GB 磁盘。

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

- Docker 部署的语音转写网关，无需 GPU，支持 Raspberry Pi/NUC/VPS
- 默认 Parakeet 模型支持 25 种欧洲语言，可换 Whisper（99 种）
- 可接入 Ollama/OpenAI 兼容模型实现听写清理、Polish 与 AI 聊天
- 兼容 OpenAI transcription API，可供自有脚本调用

## 适用场景

- 在家用服务器上自托管 iPhone 语音输入，语音不出内网
- 通过语音在任意 App 中快速输入并自动去除语气词与口误
- 用自有模型在键盘内润色文本、翻译或对话

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L35: Diction is a keyboard for your iPhone that you can talk to. Tap the mic in any app, say what you mean, and get text
> L39: **This repo is the part you run yourself.** It's a small server, the Diction gateway, that sits between the keyboar
> L55: - Any computer that runs Docker: a home server, a NUC, a Raspberry Pi 4 or 5, or a small VPS. No graphics card need

## 星数曲线

```mermaid
xychart-beta
    title "DictionLabs/Diction 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-27", "2027-01-01"]
    y-axis "stars" 267 --> 271
    line [268, 269, 270, 270]
```

2026-12-24 268 → 2027-01-01 270（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `10c5d23d96f4` · [字段定义](../../DATASET.md)*
