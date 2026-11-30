# 5235aa-web/Pebble_companionchat

⭐ 105 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/5235aa-web/Pebble_companionchat) · 个人维护 · 中文 README

**本地优先的多模态 AI 角色扮演伴侣聊天桌面应用**

基于 FastAPI + SQLite + Vue 3 + Tauri 2 的桌面与 Web 应用，面向 AI 伴侣/角色扮演聊天用户。核心机制：本地 GGUF 或云端 LLM 的流式对话、最多 3 名角色的群聊舞台、ASR→LLM→TTS 级联流式语音通话（Silero VAD 打断）、BM25 免向量库的长期记忆提取、Live2D 交互立绘与集成的画图工作室。支持导入 SillyTavern PNG/JSON/CHARX/.risum 角色卡。Windows 提供免 Python/Node 的安装包，其余平台可源码运行；本地 llama-server 不随安装包附带，需自行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ASR→LLM→TTS 级联流式语音通话，支持本地 audio.cpp 与云端语音服务
- BM25 免嵌入的长期记忆提取，无需向量库或额外模型
- 导入 SillyTavern PNG/JSON、CHARX、RisuAI .risum 角色卡并支持世界书翻译
- 最多 3 名角色的群聊舞台与 Relay 多轮自主对话

## 适用场景

- 导入现有 SillyTavern 角色卡和 JSONL 对话记录继续聊天
- 在本地 GPU/CPU 上跑 GGUF 模型与角色进行语音通话
- 给静态立绘加 Live2D 呼吸、视线追踪与 TTS 口型同步
- 多角色群聊场景编排与分支剧情创作

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7:  Lightweight, multi-sensory immersive AI character chat for local GGUF &amp; cloud models — combining branched rolep
> L38: **Pebble Companion Chat (`P.C.C`)** is a desktop and web AI companion workspace driven by text, voice, and generate
> L83: |**LLM Chat**|`llama.cpp` (`llama-server` with GGUF, `mmproj` vision & MTP), Ollama, LM Studio, any local OpenAI-co

## 星数曲线

```mermaid
xychart-beta
    title "5235aa-web/Pebble_companionchat 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 21 --> 112
    line [28, 66, 90, 97, 102, 104, 105, 105]
```

2026-11-21 28 → 2026-11-30 105（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ffb6df41a1b8` · [字段定义](../../DATASET.md)*
