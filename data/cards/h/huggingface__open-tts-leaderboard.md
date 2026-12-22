# huggingface/open-tts-leaderboard

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/huggingface/open-tts-leaderboard) · 组织维护

**TTS 模型评测脚本集：为 Open TTS 排行榜提供可复现评测**

Hugging Face Open TTS Leaderboard 的评测代码仓库：通过 HF Jobs 在 H200 等 GPU 上按流水线自动评测 TTS 模型——合成音频（generate）、ASR 转录（Qwen3-ASR/Whisper-large-v3）、说话人相似度（WavLM）、MOS 预测（UTMOS/KOMOS），再在本地计算 WER/CER、RTFx、SIM、UTMOS 等客观指标。覆盖 Seed TTS Eval、CV3、MiniMax、ZTTS2-Eval Mini 等 6 个数据集与多语种。使用前需 HF 账号、WRITE token、存储桶，并为 Seed TTS/CV3 自建私有数据集副本（许可不允许再分发）。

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

- 基于 HF Jobs 的可复现评测：每个模型家族一个文件夹提交评测作业
- 四阶段流水线：生成→转录→相似度→UTMOS，随后本地打分
- 客观指标覆盖可懂度（WER/CER）、速度（RTFx/TTFA）、音色相似度与自然度
- 数据集与语种在统一注册表中定义，支持 DRY_RUN 预演与阶段子集重跑

## 适用场景

- 把新 TTS 模型提交到 Open TTS 排行榜的评测流程
- 在自己的 HF 账号下复现 TTS 模型的多数据集评测
- 为评测管线新增数据集或语种

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository contains the code for the Open TTS Leaderboard. The leaderboard is a Gradio Space that allows users 
> L5: Hugging Face Jobs are used to launch evaluations in a reproducible manner. Each model family contains its own model 
> L17: 1. **Intelligibility**: word/character error rate (WER and CER) between the target text and the generated audio's t

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/open-tts-leaderboard 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 16 --> 28
    line [17, 18, 20, 21, 22, 23, 25, 24, 25, 26, 27, 27]
```

2026-11-23 17 → 2026-12-22 27（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3b135edc7a1e` · [字段定义](../../DATASET.md)*
