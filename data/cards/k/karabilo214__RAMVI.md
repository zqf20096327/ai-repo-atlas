# karabilo214/RAMVI

⭐ 3 · MIT · 推送 2026-11-24 · [GitHub](https://github.com/karabilo214/RAMVI) · 个人维护

**给 Windows/macOS 个人用户的本地优先 AI 平台**

面向个人用户的桌面 AI 平台：本地运行 GGUF 格式的 Qwen3（稠密与 MoE）模型，支持 speculative decoding 加速、JSON schema 输出与工具调用；含 Whisper 本地语音识别、带 diff 确认的文件 Agent、角色对话模块，以及兼容 OpenAI/Anthropic/Ollama 的本地 API。免安装，可从任意文件夹或 U 盘运行；无遥测，模型下载后可离线。限制：Windows 本地推理需支持 CUDA 13 的 NVIDIA 显卡；macOS 版仅支持云模型，暂不支持 Llama/Gemma/Mistral/DeepSeek 架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 GGUF 推理支持 Qwen3 稠密与 MoE，Q4_K_M/Q6_K/F16 量化，speculative decoding 加速
- 兼容 OpenAI/Anthropic/Ollama 的本地 API，每客户端独立密钥与 token 计数
- Whisper 本地语音识别与文件 Agent（改动先展示 diff、确认后应用）
- 免安装，可从 U 盘运行，无遥测

## 适用场景

- 无网络环境下使用聊天、语音输入与文件 Agent
- 通过本地 API 将模型接入自己的程序并按客户端计量
- 从内置 Hugging Face/Ollama 目录下载并管理本地模型

## 场景标签

`语音识别` `推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **Персональная AI-платформа для Windows и macOS.**
> L23: - **Чат.** Движок поддерживает архитектуры Qwen3 (обычные модели) и Qwen3 MoE в формате GGUF, квантования Q4_K_M, Q
> L39: |Видеокарта|**NVIDIA**, которую поддерживает CUDA 13|

## 星数曲线

```mermaid
xychart-beta
    title "karabilo214/RAMVI 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e0e178d82cab` · [字段定义](../../DATASET.md)*
