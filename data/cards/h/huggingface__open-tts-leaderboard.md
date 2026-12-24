# huggingface/open-tts-leaderboard

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/huggingface/open-tts-leaderboard) · 组织维护

**TTS 模型评测脚本集：驱动 Open TTS Leaderboard 的可复现评测流程**

Hugging Face Open TTS Leaderboard 的评测代码仓库：通过 HF Jobs 在服务器上以固定流程评测 TTS 模型，覆盖 Seed TTS Eval、CV3、MiniMax、Neyshekar、ZTTS2-Eval Mini、Gradium 等数据集与多语言切分。指标包括 WER/CER（Qwen3-ASR/Whisper-large-v3 转写后计算）、H200 上的 RTFx 与流式时延、WavLM 说话人相似度、UTMOS/KOMOS 预测 MOS。评测按模型家族分目录提交作业，结果写入用户自己的 Storage Bucket；Seed TTS 与 CV3 因许可限制需自行构建私有副本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个评测数据集、多语言切分，覆盖 zero-shot 与 TTS 配置
- 四阶段流水线：生成、ASR 转写、说话人相似度、UTMOS 打分
- 通过 HF Jobs 提交作业，同一 flavor（H200）统一测量 RTFx
- 支持环境变量控制数据集、语言、采样数与阶段子集

## 适用场景

- 为 TTS 模型在多语言基准上复现排行榜评测
- 用客观指标（WER/RTFx/SIM/UTMOS）补充人工偏好投票
- 自建私有数据集副本后跑个人评测并写入自己的 bucket

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository contains the code for the Open TTS Leaderboard. The leaderboard is a Gradio Space that allows users 
> L5: Hugging Face Jobs are used to launch evaluations in a reproducible manner. Each model family contains its own model 
> L15: While human preference is the ultimate decider, **arenas cannot scale to keep up with the pace of TTS releases**. T

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/open-tts-leaderboard 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-24"]
    y-axis "stars" 16 --> 28
    line [17, 18, 20, 21, 22, 23, 25, 24, 25, 26, 27, 27]
```

2026-11-25 17 → 2026-12-24 27（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e069cf007bd7` · [字段定义](../../DATASET.md)*
