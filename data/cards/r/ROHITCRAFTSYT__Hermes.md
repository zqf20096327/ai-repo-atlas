# ROHITCRAFTSYT/Hermes

⭐ 19 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/ROHITCRAFTSYT/Hermes) · 个人维护

**DIY 语音 AI 助手：ESP32 卫星端加本地 Python 大脑控制 PC 与智能家居**

Hermes 将约 ₹1,500 的 ESP32 做成按键说话的语音助手终端，录音推给 PC 上的 Python 大脑处理，支持英/泰米尔双语。大脑按 STT/LLM/TTS 三段提供者链依次回退，覆盖打开应用与网页、网络搜索并朗读、PC 与媒体控制、Tuya/MQTT/Home Assistant 智能家居、Chromecast 投屏、定时提醒与长期记忆。需 Python 3.11+ Windows 主机与自购硬件焊接，可 Docker 运行语音管线但 PC 控制功能在容器中无效。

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

- STT/LLM/TTS 三段提供者链，超时与限流自动切换下一个提供者
- 支持 Groq/Gnani 云端与 Ollama/LM Studio 本地模型，LLM_LOCAL_ONLY 可全程不出本机
- 智能家居接入 Tuya、MQTT 继电器、Wake-on-LAN 与 Home Assistant
- mDNS 自动发现大脑，PWA 手机/网页端可键入或语音交互

## 适用场景

- 自制一个能语音控制 PC 开应用、放歌的桌面助手
- 用语音控制 Tuya 灯泡插座和 Home Assistant 设备
- 泰米尔语/英语双语家庭语音问答与提醒
- 手机浏览器上打字或说话远程操控家中电脑

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Hermes turns a **₹1,500 ESP32** into a hands‑held voice assistant that runs on
> L15: The clever part: the ESP32 is just the *ears and mouth*. All the intelligence
> L26: Each stage is a chain. `STT_PROVIDER`, `LLM_PROVIDER` and `TTS_PROVIDER` pick the first

## 星数曲线

```mermaid
xychart-beta
    title "ROHITCRAFTSYT/Hermes 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-21"]
    y-axis "stars" 12 --> 20
    line [13, 16, 17, 18, 19, 19]
```

2026-11-22 13 → 2026-12-21 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `25a6d347a54b` · [字段定义](../../DATASET.md)*
