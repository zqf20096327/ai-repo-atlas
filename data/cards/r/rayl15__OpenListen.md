# rayl15/OpenListen

⭐ 7 · Swift · MIT · 推送 2026-12-28 · [GitHub](https://github.com/rayl15/OpenListen) · 个人维护

**iPhone 上的 Bee 可穿戴本地伴侣：转写、笔记与语音助手**

面向 Bee AI 可穿戴设备的开源 iPhone 应用，通过 BLE 接收加密音频流，在设备上完成语音转写（Parakeet 或 Apple SpeechTranscriber），生成对话笔记、待办、人物页面与可检索的记忆库；支持 hold-and-talk 语音助手，可在锁屏状态下读取邮件并起草回复，需用户确认后发送。默认模型在 iPhone 本地运行，也可指向 Mac 上的 Ollama/LM Studio 或云模型。通过 Xcode 构建，或用未签名 ipa 侧载安装；需 iOS 26+，Gmail 需自备 Google client ID。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 设备端转写与笔记，默认无账户、无云端，音频不离开手机
- 语音助手可搜索记忆/邮件/日历并在锁屏时工作，起草内容需确认
- 支持 MLX 本地模型、Ollama/LM Studio、OpenAI 兼容 API 与 Anthropic
- 提供医生就诊摘要生成与 Markdown (Obsidian) 导出，并支持任意 MCP server 连接器

## 适用场景

- 全天佩戴 Bee 记录对话并自动生成笔记与待办
- 语音提问并回放引用的原始录音片段
- 就诊后生成用药、检查与随访提示的摘要
- 免账户隐私优先地使用可穿戴 AI 记录功能

## 场景标签

`AI 助手` `语音 Agent` `语音识别` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L12: **A private, open-source second brain for the Bee AI wearable, running on your iPhone.** On-device
> L41: |**Understand**|Transcribes on device (Parakeet or Apple's SpeechTranscriber), tells your voice from others, and wr
> L46: |**Your models**|Per-task privacy: e.g. summaries stay on the phone, commands may use Claude. Apple on-device, open

## 星数曲线

```mermaid
xychart-beta
    title "rayl15/OpenListen 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-30 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8a76da4a749d` · [字段定义](../../DATASET.md)*
