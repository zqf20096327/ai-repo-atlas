# AidenAI-IO/aico-link

⭐ 91 · C · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/AidenAI-IO/aico-link) · [官网](https://aico.link/) · 组织维护 · 中文 README

**连接手机的 AI Agent 硬件：截屏观察+USB HID 操控设备**

Aico Link 是一块通过 HDMI 采集观察目标设备、经 USB HID 键鼠/触摸报文控制手机或电脑的硬件板卡，仓库提供固件 overlay、C++ 采集/音频服务、Go Agent、OTA 工具与测试基准。Agent 将截屏发送给用户配置的多模态模型，由模型决定下一步动作并写入 HID 设备节点；语音模式在板上做 VAD 后调用配置的 STT/LLM/TTS。无 Aico 托管后端，数据仅发往用户自配端点；控制路径无需越狱、ADB 或目标设备装 App。固件构建为 Debian ARM 镜像并支持 A/B 分区 OTA。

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

- HDMI 采集 + USB HID 控制的设备操作路径，无需越狱/ADB/开发者模式
- 模型后端可配置 OpenAI/OpenRouter/Kimi/Volcengine/DeepSeek/Ollama 等
- 板上硬件 VAD 语音交互，流式 STT/TTS
- 无托管后端、自托管模型，A/B 分区签名 OTA 更新

## 适用场景

- 让 AI Agent 代为操作手机上的普通应用
- 在无托管后端、自配模型端点的条件下私有部署设备 Agent
- 在 PC 上用软件模拟或经 USB/WDA 连接真机体验 Agent

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Aico Link** is the hardware. **Aico** is the AI Agent that runs on it.
> L25: - the Go Agent sends screenshots to a configured multimodal model, decides the next action, and writes keyboard, po
> L42: - **Flexible model backends** — Configure registered providers such as OpenAI, OpenRouter, Kimi, Volcengine, DeepSe

## 星数曲线

```mermaid
xychart-beta
    title "AidenAI-IO/aico-link 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 80 --> 92
    line [81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 91]
```

2026-11-25 81 → 2026-12-24 91（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `af6a3ad8837c` · [字段定义](../../DATASET.md)*
