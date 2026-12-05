# 5235aa-web/Pebble_companionchat

⭐ 105 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/5235aa-web/Pebble_companionchat) · 个人维护 · 中文 README

**本地优先的沉浸式 AI 角色扮演桌面聊天应用**

基于 Tauri 2 + FastAPI + Vue 3 的桌面/网页 AI 伴侣聊天工作区，支持文本、语音与图像多模态交互。核心机制包括分支式角色扮演、最多 3 名角色的群聊舞台、ASR→LLM→TTS 级联流式语音通话（Silero VAD 打断）、BM25 无嵌入长期记忆检索，以及可对接本地 GGUF（llama.cpp/audio.cpp）或云端 API 的统一 OpenAI 兼容接入。所有对话、角色卡与记忆数据本地存储。Windows 提供免依赖安装包，macOS/Linux 从源码运行。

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

- 支持 SillyTavern PNG/JSON/CHARX/.risum 角色卡导入与 JSONL 日志迁移
- 级联流式语音通话：ASR→LLM→TTS 循环，含 Silero VAD 打断与 TTS 口型同步
- BM25 免向量库的长期记忆提取与检索，token 感知的上下文压缩
- 可选 Live2D 立绘分解模块（需 PyTorch，其余功能无需）

## 适用场景

- 导入 SillyTavern 角色卡在本地与 AI 角色进行分支式对话
- 与多角色群聊舞台进行语音通话互动
- 用本地 GGUF 模型离线运行角色聊天
- 生成场景插画并集中管理图片画廊

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Lightweight, multi-sensory immersive AI character chat for local GGUF &amp; cloud models — combining branched rolep
> L42: **Pebble Companion Chat (`P.C.C`)** is a desktop and web AI companion workspace driven by text, voice, and generate
> L87: |**LLM Chat**|`llama.cpp` (`llama-server` with GGUF, `mmproj` vision & MTP), Ollama, LM Studio, any local OpenAI-co

## 星数曲线

```mermaid
xychart-beta
    title "5235aa-web/Pebble_companionchat 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-05"]
    y-axis "stars" 21 --> 112
    line [28, 66, 90, 97, 102, 104, 105, 105]
```

2026-11-21 28 → 2026-12-05 105（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `352d7bc09318` · [字段定义](../../DATASET.md)*
