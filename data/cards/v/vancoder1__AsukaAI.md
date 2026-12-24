# vancoder1/AsukaAI

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vancoder1/AsukaAI) · 个人维护

**本地离线语音 AI 伴侣：免按键对话、长期记忆、可改人格**

面向个人用户的桌面语音 AI 伴侣：麦克风拾音经 Moonshine 语音识别写入文字，Smart Turn 判断话说完与否，语言模型经 Ollama 本地推理后用 Pocket TTS 出声回答；支持打断、长期记忆（事实/日记分桶滚动）、桌面立绘交互与定时器、音乐、应用控制等指令执行。默认模型约 7 GB，推荐 6 GB VRAM。Windows 提供 ZIP 安装包，Linux/macOS 走 Git 源码安装，需先装 PortAudio。成人向人格设定，非儿童产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免按键对话与说话打断（回声消除 + Silero VAD）
- 长期记忆：事实与日记分层保存并按 token 限额滚动
- 人格与模型可改写：任意 ollama.com 模型、27 种语音
- Windows 桌面立绘：任务栏驻留、表情与抚摸互动

## 适用场景

- 全本地离线的语音聊天陪伴
- 通过对话控制音乐、应用、定时器等桌面任务
- 自改人格文本定制专属角色
- 低配机器上选小模型实现 CPU 运行

## 场景标签

`语音 Agent` `聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22: Asuka hears you through the microphone, writes her answer with a language model running in Ollama and says it in he
> L30: - **Interruptions**: Talk over her and she stops and answers you. It works with speakers too, and coughs and backgr
> L59: - **Disk**: The default model is 7 GB, Ollama about 3.5 GB on Windows and the rest of her under 1 GB. The 7 GB are 

## 星数曲线

```mermaid
xychart-beta
    title "vancoder1/AsukaAI 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-13 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `768c2d8b4789` · [字段定义](../../DATASET.md)*
