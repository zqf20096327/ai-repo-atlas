# coval-ai/benchmarks

⭐ 106 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/coval-ai/benchmarks) · [官网](https://benchmarks.coval.ai) · 组织维护

**语音 AI 的可复现基准测试：测 TTS/STT/S2S 延迟与准确率**

开源的语音 AI 基准测试仓库，每 30 分钟对近 40 个提供商的 TTS、STT、S2S 模型在贴近真实通话的音频（口音、噪声、混响、电话压缩等）上跑评测，结果发布到实时排行榜并可用自有 API key 复跑。测量 TTFA、WER、实时因子、语音到语音延迟等指标，含盲测 A/B Voice Arena。通过 SHA-256 固定音频、锁定评分库版本、统一排除网络握手保证可复现。面向需要评估语音模型/服务表现的团队与研究者。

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

- 每 30 分钟持续运行、覆盖近 40 个提供商的实时排行榜
- 9 种挑战性音频条件数据集（accent/noise/reverb/phonecodec 等）
- SHA-256 锚定音频 + 锁定评分库（jiwer/whisper-normalizer）的可复现契约
- 按中位数与 p25–p99 展示延迟分布，附盲测 Voice Arena

## 适用场景

- 为自己的语音 Agent 选型 STT/TTS 提供商时查询延迟与 WER 数据
- 用自备 API key 复跑基准，验证候选模型在噪声/口音场景的表现
- 跟踪某提供商服务的延迟漂移情况

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Open-source, continuously running benchmarks for speech-to-text, text-to-speech, and speech-to-speech models.**
> L14: Most voice AI benchmarks are a one-time snapshot on clean studio audio. We run ours **every 30 minutes**, against *
> L62: Missing a provider? Adapters live in `runner/src/coval_bench/providers/`, one file each. Open an issue and we'll ta

## 星数曲线

```mermaid
xychart-beta
    title "coval-ai/benchmarks 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-21", "2026-12-05"]
    y-axis "stars" 103 --> 107
    line [105, 104, 105, 106, 106]
```

2026-11-02 105 → 2026-12-05 106（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b530ddc7aea8` · [字段定义](../../DATASET.md)*
