# georgernstgraf/polished-recognition

⭐ 20 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/georgernstgraf/polished-recognition) · [官网](https://f-droid.org/packages/com.georgernstgraf.polishedrecognition) · 个人维护

**Android 语音键盘：自带 STT+LLM 口述并润色文本**

以输入法形式安装的 Android 语音键盘：切换到键盘即开始录音，音频发送到用户配置的 OpenAI 兼容 STT 服务（如 Whisper），再由所选 LLM 按自定义提示词润色（去填充词、改标点、重写或翻译）后插入任意应用的文本框。支持 19 个预设服务商与自定义 URL，可跳过 LLM 直接输出转录，提供 Workbench 管理口述记录与未完成恢复。要求 Android 10+；无账号、无中心服务器，音频仅发往用户配置的端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- STT+LLM 双段管道：先转录后按自定义提示词润色，可关闭 LLM 直接插入转录
- 19 个 OpenAI 兼容预设（含本地 Ollama/LM Studio）并支持自定义 base URL+token
- 口述可暂停/恢复，跨键盘切换时录音保留
- 可标记目标语言实现口述即翻译

## 适用场景

- 在任何应用中口述替代打字并自动清理填充词与标点
- 口述内容直接翻译成目标语言
- 用本地 Ollama 实现不出设备的语音输入

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Tap the mic, speak, and polished text appears — transcribed by the speech
> L32: 3. **Tap send** → audio goes to your STT provider (Whisper on GROQ, OpenAI, …)
> L41: - **BYO provider — or use a free one.** 19 presets (OpenAI, GROQ, OpenRouter, Cortecs, Google AI, DeepSeek, xAI, Mi

## 星数曲线

```mermaid
xychart-beta
    title "georgernstgraf/polished-recognition 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-07", "2026-12-13", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 21
    line [15, 16, 18, 19, 20, 20]
```

2026-11-26 15 → 2026-12-25 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `85c7b4fa21b8` · [字段定义](../../DATASET.md)*
