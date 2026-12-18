# egotv/open-cascade

⭐ 157 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/egotv/open-cascade) · [官网](https://huggingface.co/ego-ai/Gemma-4-31b-Persona-Voice) · 组织维护

**全本地开源语音对话管线，替代 GPT-Live**

以 LiveKit 房间为通信层、NVIDIA Parakeet 做语音识别、自训练 Gemma 4 31B 生成回复、Breeze TTS 2 合成语音的语音对话管线，全部组件可在 Mac 或 NVIDIA GPU 上本地运行，也可通过 .env 切换到 Cartesia、Deepgram、LiveKit Cloud 或任意 /v1/chat/completions 端点。./up.sh 一条命令完成依赖安装、模型选择、许可确认与各组件启动；另提供 docker compose 路径（作者注明未端到端验证）。默认 Breeze TTS 2 语音为研究非商业许可，可换 Apache-2.0 的 aiden 语音。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令启动模型服务、语音服务、LiveKit 房间、agent 与网页
- Mac（MLX）与 NVIDIA（vLLM）双路径，支持 GGUF/FP8/4-bit 多种权重
- STT/TTS/房间服务均可经 .env 切换为本地或托管 provider
- 自带盲测对比数据：31 名付费通话者中 17 对 9 偏好本系统

## 适用场景

- 在本地 Mac 或 GPU 上搭建语音对话 agent
- 为语音助手挑选本地/托管的 STT、TTS 与 LLM 组合
- 测试不同量化权重在特定 GPU 显存下的通话表现

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: LiveKit for the room, NVIDIA Parakeet for speech to text, our Gemma 4 31B fine-tune for replies, and Breeze TTS 2 fo
> L65: agent.py:  VAD -> turn detector -> speech to text -> the model (/v1/chat/completions) -> text to speech
> L74: git clone https://github.com/egotv/open-cascade && cd open-cascade && ./up.sh

## 星数曲线

```mermaid
xychart-beta
    title "egotv/open-cascade 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 67 --> 165
    line [75, 95, 123, 137, 145, 157]
```

2026-12-13 75 → 2026-12-18 157（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `468b99ad0b29` · [字段定义](../../DATASET.md)*
