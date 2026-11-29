# coval-ai/benchmarks

⭐ 106 · Python · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/coval-ai/benchmarks) · [官网](https://benchmarks.coval.ai) · 组织维护

**语音 AI 模型的可复现基准测试（TTS/STT/S2S 时延与准确率）**

Coval 维护的开源语音 AI 基准测试仓库：每 30 分钟对近 40 家提供商的 TTS、STT 与语音到语音模型持续评测，覆盖口音、噪声、混响、远场、电话压缩等真实通话条件的数据集。测量指标包括 TTFA、WER、实时因子、语音到语音时延等；音频固定 SHA-256 哈希、评分库锁定版本、方法论变更留有日期记录以保证可复现。架构为调度器+Runner+Postgres+FastAPI，全部结果可自带 API key 复跑。仓库声明为研究性质基准，结果可能不适用于生产流量。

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

- 每 30 分钟对近 40 家语音模型提供商持续评测
- 覆盖口音、噪声、混响、远场、电话压缩等 9 类挑战性音频数据集
- 音频以 SHA-256 哈希固定，jiwer/whisper-normalizer 锁定版本保证可复现
- 排行榜按中位数排序并展示 p25-p99 分布

## 适用场景

- 在贴近真实通话条件的音频上对比各 TTS/STT 模型的时延与准确率
- 自带 API key 复现排行榜数据或评测单个模型
- 持续追踪语音模型时延随时间的漂移

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Open-source, continuously running benchmarks for speech-to-text, text-to-speech, and speech-to-speech models.**
> L14: Most voice AI benchmarks are a one-time snapshot on clean studio audio. We run ours **every 30 minutes**, against *
> L96:  Scheduler       ──▶ Runner (Cloud Run Job) ──▶ Provider APIs

## 星数曲线

```mermaid
xychart-beta
    title "coval-ai/benchmarks 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-21", "2026-11-29"]
    y-axis "stars" 103 --> 107
    line [104, 105, 104, 105, 106, 106]
```

2026-10-27 104 → 2026-11-29 106（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `4c0940e4026a` · [字段定义](../../DATASET.md)*
