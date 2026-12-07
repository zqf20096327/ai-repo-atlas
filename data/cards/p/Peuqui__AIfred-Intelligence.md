# Peuqui/AIfred-Intelligence

⭐ 40 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Peuqui/AIfred-Intelligence) · [官网](https://peuqui.github.io/AIfred-Intelligence/) · 个人维护

**自托管多智能体个人助理：工具链、辩论模式、语音与本地推理**

运行在用户自有硬件上的自托管 AI 助理，通过 Web UI、Telegram、Discord、邮件与语音终端（Echo Dot）接入。核心机制：LLM 自主决定工具调用的链式执行（邮件、Nextcloud、Google Suite、文件索引、沙盒代码执行、网络研究），多智能体系统提供六种讨论模式（含 Symposion/Tribunal 辩论与子代理委派），语音覆盖 STT、多引擎流式 TTS 与声音克隆，另有摄像头人脸识别监控与 ChromaDB 长期记忆。推理默认走 llama.cpp/vLLM/Ollama 本地后端，按 VRAM 自动校准上下文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨插件自主工具链：一个提示词完成名片识别→建联系人→查日历→订日程→Telegram 回传
- 六种多智能体讨论模式与 delegate_task 子代理委派
- 语音栈：STT + 七引擎流式 TTS + 声音克隆
- 本地推理 llama.cpp/vLLM/Ollama，多 GPU VRAM 感知校准

## 适用场景

- 在自有服务器上托管不依赖云端的个人助理
- 通过 Telegram/Discord/邮件随时下达多步骤任务
- 让多个智能体辩论或互相评审后给出结论
- 在本地局域网内做摄像头监控与图像分析

## 场景标签

`AI 助手` `多智能体` `Agent 记忆` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A self-hosted AI assistant that gets things done — tool chains, sub-agents, multi-agent debates, voice, camera sur
> L9: AIfred runs on your own machine and works for you across every channel you use: it reads and answers e-mail, books a
> L24: - ⚙️ **Local inference, tuned automatically** — llama.cpp, vLLM and Ollama with VRAM-aware context calibration acro

## 星数曲线

```mermaid
xychart-beta
    title "Peuqui/AIfred-Intelligence 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-19", "2026-12-07"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-07 39 → 2026-12-07 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `427097eb4e8a` · [字段定义](../../DATASET.md)*
