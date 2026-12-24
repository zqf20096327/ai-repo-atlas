# Peuqui/AIfred-Intelligence

⭐ 40 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Peuqui/AIfred-Intelligence) · [官网](https://peuqui.github.io/AIfred-Intelligence/) · 个人维护

**自托管多智能体私人助理：邮件日程语音监控一站打理**

在自有硬件上运行的自托管 AI 助理，跨网页 UI、Telegram、Discord、邮件与 Echo Dot 语音终端响应用户。核心机制包括：OpenAI 兼容 function calling 驱动的自主工具链（邮箱、Nextcloud、Google Suite、文档索引、沙箱代码执行、网页研究、长期记忆 ChromaDB、调度器）；多智能体系统含六种讨论模式（Symposion/Tribunal 等）与子代理委托；语音部分提供 STT、七引擎 TTS 与声音克隆；另有摄像头人脸识别监控与按渠道分级的安全权限体系。本地推理由 llama.cpp、vLLM、Ollama 支撑，可跨多 GPU 做 VRAM 感知的上下文校准，无云依赖。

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

- 跨插件自主工具链，单一提示多步骤执行，任意渠道可用
- 多智能体六种辩论模式（Symposion/Tribunal/Auto-Consensus 等）与子代理委托
- 语音：STT + 七引擎流式 TTS，支持声音克隆
- RAG 长期记忆（ChromaDB + bge-m3）与摄像头人脸识别监控

## 适用场景

- 让 AI 代读并处理邮件附件，自动提取发票信息建日程
- 多智能体辩论模式产出带批评与裁决的回答
- 通过 Echo Dot 语音终端与家中助理对话并听取晨报
- 利用摄像头持续监控并在聊天中分析图像

## 场景标签

`AI 助手` `多智能体` `语音 Agent` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A self-hosted AI assistant that gets things done — tool chains, sub-agents, multi-agent debates, voice, camera sur
> L20: - 🎩 **Multi-agent system** — AIfred, Sokrates, Salomo and your own agents debate, criticise, judge — or take delega
> L24: - ⚙️ **Local inference, tuned automatically** — llama.cpp, vLLM and Ollama with VRAM-aware context calibration acro

## 星数曲线

```mermaid
xychart-beta
    title "Peuqui/AIfred-Intelligence 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-25 40 → 2026-12-24 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `72d77036bc5d` · [字段定义](../../DATASET.md)*
