# sanyam47/unleash-agent

⭐ 34 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/sanyam47/unleash-agent) · 个人维护

**本地优先语音+自主编码代理平台，让消费级 GPU 运行本地模型**

本地运行的 FastAPI 后端加浮动 3D 球体 HUD 桌面组件，提供语音控制（离线 Silero VAD + faster-whisper + Piper TTS）、Agent 工具执行、Vector-KV 文档/WinOCR 照片记忆、仓库索引，以及按模型规模自适应参数的编排（1.5B–14B+ 经 Ollama，或经 Groq/OpenRouter 云桥）。Model Forge 从 Hugging Face/Kaggle 采集数据并做云端 QLoRA 微调后烘焙 GGUF 进本地 Ollama。编码产出经 6 层 DoD 自动验证门。支持 Windows/Linux/macOS，需 Python 3.10+ 与 Ollama，Docker 可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线语音链路：Silero VAD + faster-whisper INT8 + Piper ONNX TTS 与 sub-15ms barge-in
- Vector-KV 神经记忆 + 离线 WinOCR，无需外部向量库或云嵌入 API
- 参数自适应分层（≤4B/5–15B/≥16B）动态调整上下文压缩与提示策略
- 6 层 DoD 验证门与 Docker --network none 隔离沙箱

## 适用场景

- 在 6GB 显存笔记本上离线运行语音驱动的编码代理
- 本地索引个人文档与截图并用小模型问答
- 用 Kaggle 免费云 GPU 微调 LoRA 并烘焙回本地 Ollama

## 场景标签

`语音识别` `语音合成` `编码 Agent` `微调` · 领域:编码与开发

## 证据(README 行号)

> L51: **Unleash-Agent Studio** is a **local-first Autonomous AI Operating System and Training Platform**. It gives lightw
> L44: * **Agent Studio:** Run local Ollama models (`1.5B`–`14B+`) or cloud bridges with **Vector-KV: ON/OFF** neural docu
> L74: * **Offline Silero VAD + `faster-whisper` (`base`, INT8 CPU):** Pairs quick ambient noise calibration (`adjust_for_

## 星数曲线

```mermaid
xychart-beta
    title "sanyam47/unleash-agent 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-15"]
    y-axis "stars" 28 --> 35
    line [29, 31, 32, 33, 34, 34]
```

2026-11-29 29 → 2026-12-15 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `15cff91c551d` · [字段定义](../../DATASET.md)*
