# ThinkOffApp/tensorfold-iphone

⭐ 446 · Swift · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ThinkOffApp/tensorfold-iphone) · 组织维护 · 中文 README

**iPhone 离线语音/文字聊天应用，本地运行 Qwen4-35B**

iOS 应用（LocalFrontier for iPhone），通过 TensorFold 引擎在 iPhone 上离线运行 5 个模型（3.5B 至 Qwen4-35B-A3B），提供文字与语音聊天、图片问答、Canvas 网页生成、日历/提醒/笔记工具调用，以及 Gmail/Drive/Slack 的 Bridge 接入。语音链路使用 Apple 端侧 SFSpeechRecognizer 与本地语音合成，无服务器调用；模型下载带 SHA-256 校验。需要 8 GB RAM 的 iPhone，Qwen4 需约 47 GB 存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 8 GB iPhone 上离线运行 Qwen4-35B-A3B（MoE，活跃专家按需从闪存流式读取）
- 端侧语音聊天：SFSpeechRecognizer + 本地 TTS，飞行模式可录 demo
- 五个可选模型，SHA-256 校验、可断点续传的 Wi-Fi 后台下载或 USB 拷贝
- Bridges 接入 Google（Gmail/日历/Drive）与 Slack，消息发送需用户确认

## 适用场景

- 在没有网络时在手机上进行语音对话
- 本地询问照片内容并生成小型网页或游戏
- 把 Gmail、Drive、Slack 接入本地模型进行搜索与读取

## 场景标签

`聊天机器人` `语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat on iPhone. Choose from five AI models, up to Qwen4-35B, all running on the phone
> L69: No server and no cloud calls: the 35B language model, speech recognition, and spoken replies all run locally on you

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-iphone 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 79 --> 479
    line [112, 197, 305, 356, 390, 414, 424, 432, 433, 438, 441, 446]
```

2026-12-10 112 → 2026-12-24 446（+334）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1b0fd5d70341` · [字段定义](../../DATASET.md)*
