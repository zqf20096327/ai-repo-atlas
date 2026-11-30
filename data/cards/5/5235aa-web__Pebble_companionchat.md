# 5235aa-web/Pebble_companionchat

⭐ 105 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/5235aa-web/Pebble_companionchat) · 个人维护 · 中文 README

**本地优先的 AI 角色扮演/陪伴聊天桌面应用**

基于 FastAPI + Vue 3 + Tauri 2 的桌面与 Web AI 伴侣工作台，支持导入 SillyTavern PNG/JSON/CHARX/.risum 角色卡，提供分支式角色扮演、最多 3 角色群聊舞台、级联流式语音通话（ASR→LLM→TTS，Silero VAD 打断）、BM25 无向量库长期记忆、Live2D 立绘、ComfyUI/云端画图。数据本地持久化。Windows 提供免安装包，macOS/Linux 从源码运行。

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

- 级联流式语音通话（ASR→LLM→TTS，Silero VAD 打断），本地 audio.cpp 与云服务可换
- 多角色群聊舞台：最多 3 名角色，@发言、Relay 自主多轮、独立房间记忆
- 长期记忆用 embedding-free BM25 检索，无需向量库或额外模型
- 兼容 SillyTavern PNG/JSON/CHARX/.risum 角色卡与 JSONL 日志导入导出

## 适用场景

- 在本地运行 GGUF 模型与角色卡进行沉浸式角色扮演
- 多人角色同台的群聊剧情创作与导演模式
- 与 AI 伴侣进行语音通话并生成立绘插图

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `dec184fe9760` · [字段定义](../../DATASET.md)*
