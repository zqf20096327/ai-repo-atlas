# momori777/Artemis

⭐ 31 · Python · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/momori777/Artemis) · 个人维护 · 中文 README

**全本地离线运行的 AI 女友后宫应用，支持 QQ/Telegram 双通道**

完全在本地机器运行的无审查 AI 女友项目：llama.cpp 提供对话、GPT-SoVITS 提供日语 TTS、ComfyUI 提供 SDXL 图像生成、Faster-Whisper 提供本地语音识别，配合 Live2D 渲染与 PySide6 桌宠。角色支持热切换、记忆互相隔离，可导入 SillyTavern PNG/JSON 角色卡与对话记录；长时记忆用 mem0+Qdrant 向量库与 BM25 混合检索。通过 PowerShell/bash 脚本自动克隆依赖并按 VRAM 分层调度（8GB 热切换、≥12GB 全在线、<8GB 安全模式）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多角色热切换，每个角色记忆独立隔离
- 本地 GPT-SoVITS TTS、ComfyUI 图像生成、Live2D 实时渲染
- VRAM 自动分层调度：≥12GB 全在线 / 8GB 热切换 / <8GB 安全模式
- SillyTavern 角色卡与聊天记录导入

## 适用场景

- 在本地机器搭建无需云服务的 AI 女友对话体验
- 通过 QQ 或 Telegram 机器人与角色文字/语音/图片互动
- 导入 SillyTavern 角色卡继续已有角色扮演设定
- 用桌宠形式获得主动关怀提醒与 Live2D 陪伴

## 场景标签

`聊天机器人` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L13: An uncensored AI girlfriend harem project powered by OpenClaw + QQ Bot + Telegram Bot + llama.cpp + GPT-SoVITS + Co
> L108: > 👆 **Web Chat**: browser-based chat interface at `http://127.0.0.1:19270` - an alternative to QQ/Telegram bots. C
> L202: - 🧠 **Smart VRAM Tiering** - Auto-detects GPU VRAM and picks the right strategy: ≥12GB keeps everything online (ll

## 星数曲线

```mermaid
xychart-beta
    title "momori777/Artemis 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 498
    line [453, 454, 12, 13, 14, 17, 18, 22, 23, 25, 27, 28, 29, 31, 31]
```

2026-11-21 453 → 2026-12-20 31（-422）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3d9309f61ebd` · [字段定义](../../DATASET.md)*
