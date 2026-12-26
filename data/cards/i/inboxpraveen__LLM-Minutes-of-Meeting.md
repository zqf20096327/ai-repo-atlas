# inboxpraveen/LLM-Minutes-of-Meeting

⭐ 177 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/inboxpraveen/LLM-Minutes-of-Meeting) · [官网](https://inboxpraveen.github.io/projects/project-8.html) · 个人维护

**把会议录音转成转录、决定事项与行动项的自托管工具**

自托管的 Web 应用：上传会议录音/视频后经 Celery+Redis 后台任务完成转写与 LLM 摘要，输出带说话人标签的转录、决定与行动项，长录音分段处理后合并以绕过上传与上下文限制。转写与摘要的后端在设置页自由切换，支持本地模型与多家云服务，API key 加密存于本地目录。Docker 一键启动，提供健康检查、Prometheus 指标与任务取消/重试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 转写后端可选 Deepgram/AssemblyAI/ElevenLabs/Sarvam 或本地 Whisper（无 API key）
- 摘要接任意 OpenAI 兼容端点，含 Ollama/LM Studio/vLLM 本地运行
- Celery+Redis 后台任务，支持进度、取消与重试，长录音分段合并
- 数据全部留存本地，无遥测，API key 加密存储

## 适用场景

- 把团队会议录像整理成带行动项的会议纪要
- 本地运行 Whisper 与本地 LLM，敏感会议音频不出机器
- 处理超长录音并追踪转写/摘要任务状态

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L1: MoM AI. Recorded meetings become summaries, decisions and action items.
> L11: Upload a meeting recording, get structured minutes back. Transcription and summarisation run on
> L22:  Mistral, Cerebras, Anthropic, Gemini, or Ollama / LM Studio / vLLM on your own hardware

## 星数曲线

```mermaid
xychart-beta
    title "inboxpraveen/LLM-Minutes-of-Meeting 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 175 --> 178
    line [176, 177, 177]
```

2026-11-27 176 → 2026-12-26 177（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `926ce24573d1` · [字段定义](../../DATASET.md)*
