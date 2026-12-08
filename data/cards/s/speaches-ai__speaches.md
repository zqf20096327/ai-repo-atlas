# speaches-ai/speaches

⭐ 3,803 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/speaches-ai/speaches) · [官网](https://speaches.ai/) · 组织维护

**OpenAI API 兼容的语音转录/翻译/TTS 推理服务器**

提供 OpenAI API 兼容的 HTTP 服务器，覆盖流式语音转录、翻译与语音生成：STT 由 faster-whisper 驱动，TTS 使用 piper 与 Kokoro 模型。支持通过 chat completions 端点做文本转音频、音频转文本 sentiment 摘要及语音到语音交互；模型可按请求动态加载/卸载，支持 GPU 与 CPU、Docker 部署和 Realtime API。定位为『TTS/STT 版的 Ollama』，安装文档见 speaches.ai。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI API 兼容，现有 OpenAI 工具与 SDK 可直接使用
- 流式转录经 SSE 实时返回
- 按请求动态加载/卸载模型
- TTS 由 Kokoro 与 piper 驱动，支持 GPU/CPU 与 Docker 部署

## 适用场景

- 给应用提供本地 OpenAI 兼容的转录/翻译/TTS API
- 搭建可动态切换模型的语音服务后端
- 用现有 OpenAI SDK 接入流式语音转录

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: `speaches` is an OpenAI API-compatible server supporting streaming transcription, translation, and speech generation
> L9: - OpenAI API compatible. All tools and SDKs that work with OpenAI's API should work with `speaches`.

## 星数曲线

```mermaid
xychart-beta
    title "speaches-ai/speaches 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3754 --> 3807
    line [3758, 3761, 3764, 3763, 3762, 3763, 3765, 3769, 3771, 3774, 3775, 3774, 3775, 3778, 3782, 3786, 3787, 3788, 3791, 3793, 3795, 3796, 3799, 3801, 3803, 3803]
```

2026-11-08 3,758 → 2026-12-08 3,803（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `3d2e3427dcfa` · [字段定义](../../DATASET.md)*
