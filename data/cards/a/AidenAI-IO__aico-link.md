# AidenAI-IO/aico-link

⭐ 86 · C · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/AidenAI-IO/aico-link) · [官网](https://aico.link/) · 组织维护 · 中文 README

**让 AI Agent 通过 HDMI 采集+USB HID 操作手机的硬件**

Aico Link 是一块口袋大小的硬件板，固件、C++ 硬件服务与 Go Agent 运行时都由本仓库提供：通过 HDMI-to-CSI 桥采集目标手机/电脑的屏幕，经 USB HID 写入键盘、指针/触摸等报告来控制设备，无需越狱、ADB 或在目标机上装应用。Go Agent 将截图发给用户配置的多模态模型决定下一步动作，并支持硬件 VAD 与流式 STT/LLM/TTS 的语音模式；所有 LLM/STT/TTS 端点均由用户自行配置，无 Aico 托管后端。提供 PC 软件模拟版与 Docker 沙箱用于先体验再购硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HDMI 采集观察 + USB HID 控制的通用设备操控路径，无需目标机安装应用
- Go Agent 将截图发给多模态模型并生成 HID 报告执行动作
- 硬件 VAD 语音模式，配置 STT/LLM/TTS 端点实现语音交互
- 无托管后端、数据仅发送到用户自配端点，支持自托管模型

## 适用场景

- 用 AI Agent 代为操作手机或电脑上的普通应用
- 不便开启 ADB/开发者模式的设备远程自动化控制
- 本地自托管模型，数据不出自己基础设施

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: - the Go Agent sends screenshots to a configured multimodal model, decides the next action, and writes keyboard, po
> L5: **Aico Link** is the hardware. **Aico** is the AI Agent that runs on it.
> L66: - **Go Agent**: the device-side LLM runtime, voice loop, skills, memory, and built-in screenshot/HID/audio/shell to

## 星数曲线

```mermaid
xychart-beta
    title "AidenAI-IO/aico-link 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 69 --> 87
    line [70, 71, 72, 73, 74, 75, 77, 78, 81, 82, 83, 84, 85, 86, 86]
```

2026-11-08 70 → 2026-12-08 86（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `94b694f66371` · [字段定义](../../DATASET.md)*
