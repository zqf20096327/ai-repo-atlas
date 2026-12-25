# Somnius/shadowrealms-ai

⭐ 22 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Somnius/shadowrealms-ai) · 个人维护

**自托管 AI 讲述人 Web 应用，运行 World of Darkness 跑团编年史**

自托管的 Web 应用，用于在 Classic（oWoD Revised）与 V5 两种规则下运行 World of Darkness 编年史：服务端掷骰并从角色卡计算骰池，Discord 风格聊天，AI 讲述人用本地模型（llama-swap 或 LM Studio）按玩家语言回答，用 bge-m3 嵌入在 ChromaDB 中做长期记忆与规则书检索；语音部分提供朗读、录音转录（Piper/Pocket TTS、tinyasr 与 Whisper）；支持 Docker 或无 root 原生安装，界面与讲述人支持英语和希腊语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Classic（Revised）与 V5 双规则集的服务端骰池计算与骰卡
- 本地 LLM 按角色分工（英语/希腊语讲述人、翻译、分类器），支持 ChromaDB + bge-m3 的 RAG 记忆
- 语音朗读与转录：Piper/Pocket TTS、GPU Whisper、CPU tinyasr 回退
- 可选接入 Anthropic 或 OpenAI 云端 API key，默认关闭

## 适用场景

- 自托管跑团平台，用 AI 讲述人运行 oWoD/V5 编年史
- 玩家用语音朗读、录音转录参与文字跑团
- 英语/希腊语混合交流的团内实时翻译

## 场景标签

`RAG` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L44: ShadowRealms AI is a web app for running World of Darkness chronicles with an AI Storyteller. You host it yourself,
> L88: - Roles instead of one model: English Storyteller, Greek Storyteller, chronicler, translator, utility and classifie
> L89: - English with Strata Qwen4-35B-A3B (about 155 tokens/s, a reply in about 2.7 s once loaded), Greek with `llama-kri

## 星数曲线

```mermaid
xychart-beta
    title "Somnius/shadowrealms-ai 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-25"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-26 21 → 2026-12-25 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `630705c3f3c2` · [字段定义](../../DATASET.md)*
