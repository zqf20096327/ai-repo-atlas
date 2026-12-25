# pitkadev/duma

⭐ 3 · C · MIT · 推送 2026-12-18 · [GitHub](https://github.com/pitkadev/duma) · 组织维护 · 中文 README

**M5Stack Cardputer ADV 的语音对话 AI 聊天固件**

运行在 M5Stack Cardputer ADV（ESP32-S3）上的聊天固件：用户键入或按住 Opt 键语音提问，回答流式显示在屏幕上并用神经网络语音朗读，聊天记录存于 SD 卡。通过手机扫描二维码的设置页配置 Wi-Fi 与 API key，key 保存在设备 NVS 中。支持 Groq、OpenAI、OpenRouter、Featherless 或任意 OpenAI 兼容服务；语音输入固定经 Groq Whisper 转写。提供 M5Burner、Pusk 启动器、Web flasher、esptool 四种烧录方式；需 PlatformIO 从源码构建。仅支持 Cardputer ADV，原版 Cardputer 不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住 Opt 说话，Groq Whisper 转写语音输入（最长 30 秒，需 SD 卡）
- Microsoft 神经语音朗读回答，Google 语音作为回退
- 手机扫码配置：Wi-Fi、服务选择、API key 无需连电脑
- 支持任意 OpenAI 兼容服务地址（Ollama、LM Studio 等）

## 适用场景

- 在 Cardputer ADV 上随时键入或语音提问，获得朗读回答
- 用免费 Groq key 搭建不依赖电脑的语音问答设备
- 指向局域网内自己的 OpenAI 兼容服务器做本地对话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L8:  Ask anything on your Cardputer: type it, or hold a key and say it.
> L29: |🎙️ **Voice input**|Hold **Opt**, speak, let go: Groq Whisper turns it into text. Up to 30 s with an SD card|
> L220: aloud, the menu and every screen. The other services use the same OpenAI-compatible API. The

## 星数曲线

```mermaid
xychart-beta
    title "pitkadev/duma 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `af9349a928c1` · [字段定义](../../DATASET.md)*
