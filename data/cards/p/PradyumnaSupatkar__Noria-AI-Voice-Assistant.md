# PradyumnaSupatkar/Noria-AI-Voice-Assistant

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/PradyumnaSupatkar/Noria-AI-Voice-Assistant) · [官网](https://trynoria.com) · 个人维护

**Windows 本地运行的隐私优先 AI 语音助手，支持桌面自动化**

面向 Windows 用户的本地优先开源语音助手：通过 Ollama 本地推理理解自然语言请求，执行应用启动、窗口管理、文件操作、系统控制与浏览器交互等桌面动作。支持打字、按键说话与"Hey Noria"免唤醒三种交互模式，语音识别用 Parakeet/Whisper、合成用 Kokoro，均本地运行。当前以源码分发（v0.9.0），需 Python 3.12 与 Ollama，图形界面与安装器尚未提供；敏感操作受确认与拒绝策略约束，持久记忆用 Windows DPAPI 加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地推理与语音处理，持久记忆经 Windows DPAPI 加密
- 三种交互模式：打字、按键说话、"Hey Noria" 免唤醒
- 可选浏览器扩展（Chrome/Brave）支持网页交互与 YouTube 控制
- 分级安全策略：确认、澄清、两阶段确认与阻止操作

## 适用场景

- 免手持地用语音控制 Windows 上的应用和文件操作
- 在不依赖云端服务的前提下使用本地大模型助手
- 通过浏览器扩展让助手操作网页和 YouTube

## 场景标签

`GUI 自动化` `AI 助手` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L9:  A local-first, open-source AI voice assistant for Windows.
> L40: Instead of limiting conversations to a chat window, Noria
> L48: Language model inference and speech processing run locally,

## 星数曲线

```mermaid
xychart-beta
    title "PradyumnaSupatkar/Noria-AI-Voice-Assistant 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-18", "2026-12-24"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-10 5 → 2026-12-24 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2c8260994797` · [字段定义](../../DATASET.md)*
