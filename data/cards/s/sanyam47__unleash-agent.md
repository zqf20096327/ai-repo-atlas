# sanyam47/unleash-agent

⭐ 34 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/sanyam47/unleash-agent) · 个人维护

**本地优先的语音控制 AI 工作室与自主编码代理平台**

Windows 桌面端运行的应用：通过 Ollama 运行 1.5B–14B+ 本地模型，提供 Silero VAD + faster-whisper 离线语音输入、悬浮 3D HUD、Vector-KV 本地文档/照片记忆（WinOCR）、基于 Windows UIA 的桌面操作循环、CDP 浏览器自动化，以及 Builder→Verifier→Auditor 多代理 swarm 与 6 层 DoD 代码验证门。Model Forge 支持从 Hugging Face/Kaggle 采集数据并经云端 QLoRA 微调后回写 GGUF 到本地 Ollama。需本地 GPU（如 RTX 3050 6GB），Windows 环境依赖较深。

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

- 离线语音链路：Silero VAD + faster-whisper + Piper ONNX TTS，支持自定义唤醒词
- Vector-KV 本地记忆 + WinOCR 离线文档/照片扫描，无需外部向量库或云端 embedding
- 6 层 DoD 验证门（AST 语法/安全扫描/Docker 隔离/浏览器门等）约束代码完成判定
- 参数自适应架构按模型规模（≤4B/5B–15B/≥16B）调整上下文压缩与回退策略

## 适用场景

- 在没有网络的机器上通过语音驱动本地模型完成编码任务
- 让代理自动执行 Windows 桌面与浏览器中的多步操作流程
- 用 Kaggle 免费 GPU 微调后把人格烘焙进本地 Ollama 模型

## 场景标签

`多智能体` `浏览器自动化` `语音识别` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L47: * **Agent Studio:** Run local Ollama models (`1.5B`–`14B+`) or cloud bridges with **Vector-KV: ON/OFF** neural docu
> L54: **Unleash-Agent Studio** is a **local-first Autonomous AI Operating System and Training Platform**. It gives lightw
> L80: * **Offline Silero VAD + `faster-whisper` (`base`, INT8 CPU):** Pairs quick ambient noise calibration (`adjust_for_

## 星数曲线

```mermaid
xychart-beta
    title "sanyam47/unleash-agent 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-23"]
    y-axis "stars" 28 --> 35
    line [29, 31, 32, 33, 34, 34]
```

2026-11-29 29 → 2026-12-23 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `c2d8b0779f2e` · [字段定义](../../DATASET.md)*
