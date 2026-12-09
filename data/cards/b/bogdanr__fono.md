# bogdanr/fono

⭐ 34 · Rust · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/bogdanr/fono) · [官网](https://fono.page) · 个人维护

**Linux 下的本地优先按键语音输入与语音助手**

面向 Linux 的单二进制语音工具：按热键说话，文字输入到焦点窗口，或向 LLM 助手提问并语音播回答。内置 Whisper 语音转文字、llama.cpp 本地模型、TTS、唤醒词与说话人识别；每个阶段可独立切换到云端服务商。提供安装脚本、发行版包、无头服务器模式与 Docker 容器，可作为 Home Assistant 等设备的 Wyoming/OpenAI 兼容语音后端。macOS 与 Windows 为实验性移植。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制包含 STT/TTS/本地 LLM/唤醒词/说话人识别完整语音栈
- 每阶段可独立切换本地或云端服务商，热重载无需重启
- 支持 Wyoming 协议与 OpenAI/Ollama 兼容 API，可作局域网语音后端
- 跨厂商 GPU 加速（Vulkan：NVIDIA/AMD/Intel）

## 适用场景

- 在任意应用中按键口述文字
- 作为 Home Assistant 的本地语音后端
- 通过语音驱动 Claude Code 等 MCP 编码代理
- 在无头服务器上为全屋设备提供语音服务

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5: Press a key and speak, and Fono types into any app, answers as a voice assistant,
> L7: (speech-to-text, natural voices, a local LLM, wake word, speaker ID)
> L65: - 🔒 **Local-first, actually.** With the default setup nothing leaves your machine. Whisper speech-to-text and a sha

## 星数曲线

```mermaid
xychart-beta
    title "bogdanr/fono 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-28", "2026-12-09"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-10 32 → 2026-12-09 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5af9b7940272` · [字段定义](../../DATASET.md)*
