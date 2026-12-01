# AidenAI-IO/aico-link

⭐ 83 · C · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/AidenAI-IO/aico-link) · [官网](https://aico.link/) · 组织维护 · 中文 README

**让 AI Agent 通过 HDMI 采集与 USB HID 操作手机/电脑的硬件固件**

Aico Link 是一块硬件开发板及其固件仓库，其上的 AI Agent（Aico）通过 HDMI 转 CSI 采集目标设备屏幕，并经 USB gadget HID（键盘/指针/触摸）控制普通手机或桌面应用，不依赖目标设备的自动化 API，无需越狱、ADB 或开发者模式。Go Agent 将截图发送给用户配置的多模态模型决策下一步动作，语音模式在板上做 VAD 后调用外置 STT/LLM/TTS 端点；无官方后端，数据仅发往用户配置的服务。仓库含 C++ 服务、Go Agent、OTA 工具、测试与基准，并支持在 PC 上以软件模拟方式运行。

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

- HDMI 采集观察 + USB HID 控制的通用设备操作路径，无需越狱/ADB/开发者模式
- 模型后端可配置（OpenAI/OpenRouter/Kimi/DeepSeek/Volcengine/Ollama 等），无官方托管后端
- 硬件 VAD 与流式 STT/TTS 的实时语音交互
- A/B 分区 OTA 更新、签名清单与健康确认

## 适用场景

- 在不安装配套 App 的前提下让 AI 操作手机上的普通应用
- 通过语音与设备上的 AI Agent 对话执行任务
- 在 PC 上以软件模拟方式试用 Agent 并连接真实 Android/iOS 手机
- 对自托管模型端点搭建私有化的设备控制 Agent

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Aico Link** is the hardware. **Aico** is the AI Agent that runs on it.
> L26: - the Go Agent sends screenshots to a configured multimodal model, decides the next action, and writes keyboard, po
> L43: - **Flexible model backends** — Configure registered providers such as OpenAI, OpenRouter, Kimi, Volcengine, DeepSe

## 星数曲线

```mermaid
xychart-beta
    title "AidenAI-IO/aico-link 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-01"]
    y-axis "stars" 65 --> 84
    line [66, 67, 69, 68, 69, 70, 71, 72, 73, 74, 75, 77, 78, 81, 82, 83, 83]
```

2026-10-27 66 → 2026-12-01 83（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f966fb5f34b2` · [字段定义](../../DATASET.md)*
