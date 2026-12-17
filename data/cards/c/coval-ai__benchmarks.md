# coval-ai/benchmarks

⭐ 107 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/coval-ai/benchmarks) · [官网](https://benchmarks.coval.ai) · 组织维护

**给开发者的语音 AI 模型可复现基准测试**

开源语音 AI 基准测试仓库，每 30 分钟对近 40 家提供商的 TTS/STT/S2S 模型在真实通话风格音频（口音、噪声、混响、电话压缩等 8 类条件）上测量延迟与准确率。评分库版本锁定、音频以 SHA-256 哈希校验、方法学变更留痕。提供 pytest 离线测试与 docker compose 全栈（Postgres+FastAPI+runner）自运行方式，榜单数据全部来自本仓库，可用自己的 API key 复跑。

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

- 覆盖 TTS/STT/S2S 三类模型与语音盲测 Arena，每 30 分钟持续运行
- 8 类挑战性音频条件数据集，每个片段 SHA-256 哈希校验防篡改
- 中位数+p25–p99 展示延迟分布，排除网络握手时间统一测量
- 评分库 jiwer/whisper-normalizer 在 uv.lock 中锁定

## 适用场景

- 为自己的语音应用选型 TTS/STT/S2S 模型前查看实时榜单
- 用自己的 API key 在本地复现基准测试结果
- 接入新提供商适配器并提交贡献

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Open-source, continuously running benchmarks for speech-to-text, text-to-speech, and speech-to-speech models.**
> L111: Built by Coval, which does simulation and evaluation for voice and chat agents.

## 星数曲线

```mermaid
xychart-beta
    title "coval-ai/benchmarks 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-12-10", "2026-12-17"]
    y-axis "stars" 104 --> 108
    line [105, 106, 107, 107]
```

2026-11-18 105 → 2026-12-17 107（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5b12b8b1f496` · [字段定义](../../DATASET.md)*
