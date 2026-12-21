# ixchen0123/glyvox

⭐ 6 · Swift · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/ixchen0123/glyvox) · [官网](https://glyvox.com) · 个人维护 · 中文 README

**Apple Silicon Mac 上的本地听写与语音转写工具**

面向 Apple Silicon Mac 的开源听写与转写应用：按快捷键将语音转成文本并插入光标，支持按应用分配不同写作配置（Clean/Verbatim 等），提供粘贴前标记审查以防清理改动原意。语音识别与文本精修两个阶段均可选本地模型（WhisperKit、Parakeet、SenseVoice 等多种引擎）或用户自带 API key 的云服务。提供 glyvox CLI 供脚本与 Claude Code/Codex 等 agent 批量转写，需先在设置中开启命令行控制。官方提供签名安装包与 Homebrew 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音识别支持 WhisperKit、Parakeet、Qwen3-ASR、SenseVoice、FireRedASR2 等多引擎
- 粘贴前审查机制可标记并恢复被 AI 精修改动的措辞
- glyvox CLI 支持批量转写并可为 Claude Code/Codex 安装 Skill
- 可录音或导入音视频文件转写，支持说话人标注、版本与摘要

## 适用场景

- 在任意 Mac 应用中按快捷键听写输入文字
- 让 AI agent 批量转写录音文件夹并生成字幕
- 会议/访谈录音的本地转写与说话人整理
- 按不同应用自动套用不同的转写与精修风格

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10:  Free, open-source dictation for Apple silicon Macs.
> L101: Whisper (WhisperKit, Core ML), Parakeet (sherpa-onnx and Core ML), Qwen3-ASR and Cohere Transcribe (MLX), SenseVoi
> L109: Apple Intelligence (on-device, macOS 26), LM Studio, Ollama, llama-server or any OpenAI-compatible server, the Cla


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7afd4a8432b0` · [字段定义](../../DATASET.md)*
