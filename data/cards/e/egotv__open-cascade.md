# egotv/open-cascade

⭐ 161 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/egotv/open-cascade) · [官网](https://huggingface.co/ego-ai/Gemma-4-31b-Persona-Voice) · 组织维护

**全本地语音对语音通话的开源 GPT-Live 替代方案**

基于 LiveKit 房间服务器与 WebRTC 的全本地语音对语音通话栈：VAD 与轮次检测后经 Qwen3-ASR 做语音识别，接入 Gemma 4 31B 微调模型（MLX 或 vLLM 服务）生成回复，再经 Breeze TTS 2 合成语音。一条 `./up.sh` 命令自动完成许可确认、uv/livekit-server 安装、模型构建选择、显存与磁盘检查并启动各组件；各环节可通过 `.env` 切换为 Cartesia、Deepgram、LiveKit Cloud 或任意 `/v1/chat/completions` 端点。README 提供各显存档位的模型量化构建与实测数据，并提供 docker compose 部署路径（声明尚未端到端验证）。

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

- 一条命令启动完整通话栈（模型服务器、语音服务器、LiveKit、agent、页面）
- 全链路本地运行于 Mac（MLX）或 NVIDIA GPU（vLLM），各环节可换托管服务
- 按显存自动选择模型构建：6-bit/4-bit/FB8/4-bit W4A16/GGUF Q4_K_M
- 默认 Breeze TTS 2 为非商业许可，可切换 Apache-2.0 本地音色 aiden

## 适用场景

- 在本地 Mac 或 GPU 上搭建语音对话机器人原型
- 为直播或电话场景配置可替换云端组件的语音 agent
- 在隐私敏感场景下全本地运行语音对语音通话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **Open-source humanlike speech-to-speech, fully local alternative to GPT-Live (beat it 17 to 9 in blind calls)**
> L5: LiveKit for the room, Qwen3-ASR (Apache-2.0, 52+ languages) for speech to text, our Gemma 4 31B fine-tune for replie
> L65: agent.py:  VAD -> turn detector -> speech to text -> the model (/v1/chat/completions) -> text to speech

## 星数曲线

```mermaid
xychart-beta
    title "egotv/open-cascade 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 67 --> 169
    line [75, 95, 123, 137, 145, 157, 161, 161]
```

2026-12-13 75 → 2026-12-22 161（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `eb1f0b2ec212` · [字段定义](../../DATASET.md)*
