# HardCodeDev777/UnityNeuroSpeech

⭐ 53 · C# · MIT · 推送 2026-01-21 · [GitHub](https://github.com/HardCodeDev777/UnityNeuroSpeech) · [官网](https://hardcodedev777.github.io/UnityNeuroSpeech/) · 个人维护

**Unity 全语音 AI 角色框架：本地 STT+LLM+TTS 实现角色对话**

面向 Unity 开发者的开源框架，用于在游戏内创建全语音交互的 AI 角色：Whisper（经 whisper.unity）做语音转文字，Ollama 加载本地 LLM 生成回复，Coqui XTTS 以自定义语音合成回话，全程本地离线运行、无需云服务或 API key。支持从 LLM 输出解析情感标签与动作标签、按 Agent 配置多语音多语言（15+ 语言）、JSON 保存对话历史（可选 AES 加密）及 Unity Editor 内的 Agent 管理工具。限制：脚本后端仅兼容 Windows 的 Mono 与 IL2CPP，其他平台未计划支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper STT + Ollama LLM + Coqui XTTS 全本地语音对话链路
- 自动解析 LLM 输出中的情感标签与动作标签
- 多 Agent 各配独立语音与语言，支持 15+ 语言
- 对话历史 JSON 保存（可选 AES 加密）与 Editor 内 Agent 管理工具

## 适用场景

- 为游戏 NPC 添加可实时语音对话、有个性与记忆的 AI 角色
- 制作语音驱动的游戏玩法机制（如动作标签触发剧情/灯光）
- 实验性 AI 对话与叙事设计研究

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: UnityNeuroSpeech is an open-source framework for creating **fully voice-interactive AI agents** inside Unity.
> L19: - 💬 **Ollama** (LLM) – generates smart responses

## 星数曲线

```mermaid
xychart-beta
    title "HardCodeDev777/UnityNeuroSpeech 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-12-02", "2026-12-07"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-11-07 52 → 2026-12-07 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-24 · 置信度 high · 依据 README sha `4f54fd431987` · [字段定义](../../DATASET.md)*
