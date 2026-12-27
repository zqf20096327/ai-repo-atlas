# coderzc/open-xiaoai-bridge

⭐ 526 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/coderzc/open-xiaoai-bridge) · 个人维护 · 中文 README

**给小爱音箱接入多种外部 AI 服务的桥接器**

本项目仅提供服务端，需先在小爱音箱上刷机并安装 Rust Client。桥接器将音箱语音路由到 OpenClaw、小智 AI、OpenAI 兼容服务、QwenPaw、T3 Code 等后端，支持自定义唤醒词路由到不同 Agent、多轮连续对话、本地 VAD+SherpaASR 或接管小爱原生 ASR 两种输入模式，TTS 可选小爱原生、豆包、OpenAI 兼容服务或 MLX-Audio。另提供 HTTP API 远程播放与控制。部署方式为 Docker Compose 或本地编译运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自定义唤醒词路由到不同 AI 服务或不同 OpenClaw Agent Session
- 连续对话支持 local_asr（VAD+SherpaASR）与 xiaoai_asr 两种输入模式
- TTS provider 可选小爱原生、豆包、OpenAI 兼容服务、MLX-Audio
- HTTP API 支持远程播放文字/音频、唤醒、打断与状态查询

## 适用场景

- 让小爱音箱通过语音与 OpenClaw Agent 多轮对话
- 接入本地 Ollama/LM Studio 等 OpenAI 兼容服务作为音箱后端
- 通过 HTTP API 远程控制音箱播放文字或音频
- 用不同唤醒词在一台音箱上切换多个 AI 助手

## 场景标签

`AI 助手` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L7: **小爱音箱与外部 AI 服务（小智 AI、OpenClaw、OpenAI 兼容服务、QwenPaw、T3 Code）的桥接器**
> L9: 打破小爱音箱的封闭生态，灵活接入多种 AI 服务，提供 HTTP API 实现远程控制。
> L22: |🔌 **OpenAI 兼容服务**|接入 Hermes Agent API Server、OpenAI、Ollama、LM Studio 等 `/v1/chat/completions` 服务|

## 星数曲线

```mermaid
xychart-beta
    title "coderzc/open-xiaoai-bridge 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 478 --> 527
    line [482, 484, 486, 490, 489, 492, 494, 499, 502, 504, 505, 509, 512, 513, 514, 515, 519, 520, 521, 522, 523, 523]
```

2026-11-28 482 → 2026-12-27 523（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `84c036480aef` · [字段定义](../../DATASET.md)*
