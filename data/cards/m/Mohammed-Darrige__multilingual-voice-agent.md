# Mohammed-Darrige/multilingual-voice-agent

⭐ 6 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Mohammed-Darrige/multilingual-voice-agent) · 个人维护

**支持英/土/阿三语的语音对话 Agent 核心，含多厂商故障转移**

一个模块化的多语言（EN/TR/AR）语音 Agent 核心：浏览器端 VoiceOrb UI 与 VAD 免提采集，音频经 Groq Whisper 完成转录，经确定性安全前置护栏与 FAQ 快速通道后进入 6 厂商顺序故障转移的 LLM 对话，再由 CPU 神经 TTS sidecar 合成语音返回。支持单语言/多语言模型按环境变量选择，提供 Docker Compose、本地开发与 Vercel+Modal 无服务器三种部署路径，人设/提示词/知识切片经 src/templates 目录定制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 厂商 LLM 顺序故障转移（Groq→Cerebras→Gemini→NVIDIA NIM→OpenRouter→SambaNova）与多 key 池化冷却
- 0ms 确定性安全护栏：提示注入、密钥外泄、权限冒充前置拦截及出站 PII 扫描
- CPU 神经 TTS sidecar：惰性加载、LRU WAV 缓存、Bearer 认证与音频 DSP 后处理
- 单环境变量切换 1-3 种语言模型以控制镜像体积与内存

## 适用场景

- 为网站部署多语言语音客服助手
- 自托管或无服务器方式运行语音对话服务
- 以模板替换方式定制品牌人设与 FAQ 知识

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: A modular, production-ready **1-to-3 language (`EN` / `TR` / `AR`)** voice agent core featuring **6-provider LLM fai
> L69: |`/api/v1/voice-agent/chat`|`POST`|Security pre-guard, FAQ fast-path, 6-provider tool-calling agent, `X-Voice-Provi

## 星数曲线

```mermaid
xychart-beta
    title "Mohammed-Darrige/multilingual-voice-agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-30 6 → 2026-12-31 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0d9d7df089b0` · [字段定义](../../DATASET.md)*
