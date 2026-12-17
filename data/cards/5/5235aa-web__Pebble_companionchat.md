# 5235aa-web/Pebble_companionchat

⭐ 105 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/5235aa-web/Pebble_companionchat) · 个人维护 · 中文 README

**本地优先的 AI 角色扮演/伴侣聊天桌面应用**

基于 FastAPI + Vue 3 + Tauri 2 的桌面与 Web 端 AI 伴侣聊天应用，支持本地 GGUF 模型与云 LLM API。功能包括分支式角色扮演、最多 3 角色群聊舞台、ASR→LLM→TTS 流式语音通话、BM25 免嵌入长期记忆、Live2D 立绘、内置画图工作室，可导入 SillyTavern PNG/JSON/CHARX/.risum 角色卡并互转对话记录。Windows 提供免 Python/Node 的安装包，macOS/Linux 从源码运行；数据与角色卡本地持久化。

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

- 本地 GGUF（llama.cpp/audio.cpp）与 OpenAI 兼容云 API 双通道
- ASR→LLM→TTS 级联流式语音通话，含 Silero VAD 打断
- 免嵌入 BM25 长期记忆，无需向量库或额外模型
- 导入 SillyTavern PNG/JSON/CHARX/.risum 角色卡与 JSONL 日志

## 适用场景

- 与自定义角色卡进行文字与语音的角色扮演对话
- 在本地 GPU 上运行 GGUF 模型而不依赖云端
- 从 SillyTavern 迁移角色卡与聊天记录继续使用
- 用画图工作室为剧情生成场景插图

## 场景标签

`聊天机器人` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L7:  Lightweight, multi-sensory immersive AI character chat for local GGUF &amp; cloud models — combining branched rolep
> L87: |**LLM Chat**|`llama.cpp` (`llama-server` with GGUF, `mmproj` vision & MTP), Ollama, LM Studio, any local OpenAI-co

## 星数曲线

```mermaid
xychart-beta
    title "5235aa-web/Pebble_companionchat 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-17"]
    y-axis "stars" 21 --> 112
    line [28, 66, 90, 97, 102, 104, 105, 105]
```

2026-11-21 28 → 2026-12-17 105（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4438e1dcc2d2` · [字段定义](../../DATASET.md)*
