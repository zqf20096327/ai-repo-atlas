# egotv/open-cascade

⭐ 175 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/egotv/open-cascade) · [官网](https://huggingface.co/ego-ai/Gemma-4-31B-Persona-Voice) · 组织维护

**全本地开源语音对语音通话栈，GPT-Live 的替代方案**

将浏览器 WebRTC 音频经 LiveKit 房间送入 agent 流水线：VAD → 轮次检测 → Qwen3-ASR 转写 → Gemma 4 31B 微调模型生成回复 → 本地语音克隆 TTS（Breeze TTS 2 / Fish Audio Drama 3），各组件均在本地 Mac 或 NVIDIA GPU 上运行，也可通过 .env 切换到 Cartesia、Deepgram、LiveKit Cloud 或任意 /v1/chat/completions 端点。README 附带 31 名付费呼叫者对 GPT-Live 的盲测结果、各内存档位的硬件配置表与 GPU 显存实测数据。默认 Breeze TTS 2 声音为研究非商用许可，可用 Apache-2.0 声音替换。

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

- 一条命令 ./up.sh 启动全栈：模型服务器、语音服务器、LiveKit、agent 与网页
- 按硬件档位（36GB Mac 至 H200）自动选择模型量化与 TTS 组合
- 支持 .env 一行切换云端组件（Cartesia/Deepgram/LiveKit Cloud）
- README 给出盲测对比数据与各 GPU 档位的延迟/显存实测值

## 适用场景

- 在 Mac 或 GPU 上搭建全本地实时语音对话机器人
- 替换 OpenAI 实时语音服务为自托管方案
- 为语音 agent 混合搭配本地与云端 STT/TTS/LLM 组件

## 场景标签

`语音 Agent` `语音识别` `语音合成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L5: LiveKit for the room, Qwen3-ASR (Apache-2.0, 52+ languages) for speech to text, our Gemma 4 31B fine-tune for replie
> L65: agent.py:  VAD -> turn detector -> speech to text -> the model (/v1/chat/completions) -> text to speech
> L74: git clone https://github.com/egotv/open-cascade && cd open-cascade && ./up.sh

## 星数曲线

```mermaid
xychart-beta
    title "egotv/open-cascade 星数(近 15 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 66 --> 183
    line [75, 95, 123, 137, 145, 157, 161, 167, 169, 170, 171, 172, 173, 174, 174]
```

2026-12-13 75 → 2027-01-02 174（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `8251fb19257a` · [字段定义](../../DATASET.md)*
