# Somnius/shadowrealms-ai

⭐ 22 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Somnius/shadowrealms-ai) · 个人维护

**自托管的《黑暗世界》跑团 AI Storyteller 网络应用**

面向 World of Darkness（Classic/oWoD Revised 与 V5）跑团的 self-hosted 网络应用：服务器按角色卡计算骰池并掷骰，AI Storyteller 以本地 LLM 生成叙事回复，Discord 风格聊天支持语音朗读、录音转写（Piper/Pocket TTS、Whisper、tinyasr），ChromaDB + bge-m3 嵌入提供长期记忆与规则书检索，界面与叙事支持英语和希腊语。需 Linux 与 NVIDIA GPU，经 Docker 或无 Docker 的原生方式部署，模型经 llama-swap 或 LM Studio 在本机运行，可选接入 Anthropic/OpenAI 云 API（默认关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Classic 与 V5 两版规则骰制均在服务端实现，骰卡为真实掷骰
- 本地语音链路：TTS 朗读、录音转写、tinyasr CPU 转写、转录纠错
- 多角色模型分工（英/希叙事、编年史、翻译、分类器）+ ChromaDB RAG 记忆
- 按角色卡自动计算骰池（专精、Hunger、损伤）

## 适用场景

- 自托管跑团服务器，用 AI 担任 World of Darkness 编年史的 Storyteller
- 玩家用语音与 AI 叙事者对话并转写发言
- 希腊语玩家以母语参与英语团（内置翻译与朗读）

## 场景标签

`RAG` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L44: ShadowRealms AI is a web app for running World of Darkness chronicles with an AI Storyteller. You host it yourself,
> L88: - Roles instead of one model: English Storyteller, Greek Storyteller, chronicler, translator, utility and classifie
> L118: You need Linux and an NVIDIA GPU (strongly recommended), plus one of two ways to run it:

## 星数曲线

```mermaid
xychart-beta
    title "Somnius/shadowrealms-ai 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-23"]
    y-axis "stars" 20 --> 24
    line [23, 22, 21, 22, 22]
```

2026-11-24 23 → 2026-12-23 22（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e02bf57a4c76` · [字段定义](../../DATASET.md)*
