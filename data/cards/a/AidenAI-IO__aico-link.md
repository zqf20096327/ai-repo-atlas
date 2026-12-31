# AidenAI-IO/aico-link

⭐ 93 · C · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/AidenAI-IO/aico-link) · [官网](https://aico.link/) · 组织维护 · 中文 README

**AI Agent 硬件固件：通过 HDMI 采集与 USB HID 操控手机/电脑**

Aico Link 是一块可通过手机 USB-C 供电的口袋尺寸硬件板，配套固件、C++ 硬件服务与 Go Agent 运行时。它经 HDMI-to-CSI 桥捕获目标设备屏幕，通过复合 USB gadget（键盘/指针/HID/ECM 网络）注入输入事件，Agent 将截图发给用户配置的多模态模型来决定下一步操作，从而在无需越狱、ADB 或定制 App 的情况下操控普通移动/桌面应用。另含语音模式（硬件 VAD、STT/LLM/TTS）、持久记忆、技能更新、OTA A/B 升级；无官方托管后端，所有模型端点由用户自行配置，支持自托管。硬件未出货前可在 PC/Docker 沙箱模拟运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- HDMI 观察输入 + USB HID 控制输出，不依赖应用自动化 API，无需越狱/ADB/开发者模式
- 模型后端可配置：OpenAI、OpenRouter、Kimi、火山引擎、DeepSeek、Ollama 等，Claude/Gemini 经 OpenRouter 使用
- 硬件 VAD 语音模式，无唤醒词、亚 100ms 延迟，流式 STT/TTS
- A/B 分区签名 OTA、记忆/技能数据可导出迁移

## 适用场景

- 让 AI Agent 代替我操作手机上的普通 App
- 在目标设备上以语音对话方式下达指令
- 需要数据不出本机基础设施的自托管 Agent 部署

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Aico Link** is the hardware. **Aico** is the AI Agent that runs on it.
> L25: - the Go Agent sends screenshots to a configured multimodal model, decides the next action, and writes keyboard, po

## 星数曲线

```mermaid
xychart-beta
    title "AidenAI-IO/aico-link 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 82 --> 94
    line [83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 93]
```

2026-12-02 83 → 2026-12-31 93（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9dfe0b5c31be` · [字段定义](../../DATASET.md)*
