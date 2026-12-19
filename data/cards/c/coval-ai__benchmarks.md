# coval-ai/benchmarks

⭐ 107 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/coval-ai/benchmarks) · [官网](https://benchmarks.coval.ai) · 组织维护

**为开发者提供可复现的语音 AI（TTS/STT/S2S）延迟与准确率基准**

开源的持续运行基准仓库，每 30 分钟对约 40 个 provider 的 TTS、STT、S2S 模型测量延迟与准确率：TTS 测 TTFA、实时率与合成音频 WER，STT 测归一化后 WER 与首包/末段延迟，S2S 测模拟通话的语音到语音延迟，另有 Bradley-Terry 盲测 Voice Arena。音频数据集覆盖口音、噪声、混响、电话压缩等条件并钉住 SHA-256 哈希；排名取中位数并展示 p25–p99。完整栈依赖 Docker Compose（Postgres、API、runner），离线测试无需密钥。README 声明结果基于钉定的数据集与版本，不保证泛化到生产流量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 30 分钟对近 40 个 provider 持续运行基准
- TTS/STT/S2S 三类基准加 Voice Arena 盲测
- 音频数据集按 9 种条件组织并以 SHA-256 哈希钉定
- 评分钉定（jiwer 锁定在 uv.lock）保证可复现

## 适用场景

- 对比不同 TTS/STT/S2S 模型的延迟与准确率
- 用自己的 API key 复现排行榜数字
- 测试模型在口音、噪声、电话压缩等真实音频条件下的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Open-source, continuously running benchmarks for speech-to-text, text-to-speech, and speech-to-speech models.**
> L14: Most voice AI benchmarks are a one-time snapshot on clean studio audio. We run ours **every 30 minutes**, against *
> L60: AssemblyAI · Alibaba · Azure · Baseten · Cartesia · Deepdub · Deepgram · ElevenLabs · Fish Audio · Fluxions · Gemin

## 星数曲线

```mermaid
xychart-beta
    title "coval-ai/benchmarks 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-10", "2026-12-19"]
    y-axis "stars" 104 --> 108
    line [105, 106, 107, 107]
```

2026-11-20 105 → 2026-12-19 107（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9dc5a696fd5f` · [字段定义](../../DATASET.md)*
