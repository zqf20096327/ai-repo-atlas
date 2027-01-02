# huggingface/open-tts-leaderboard

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/huggingface/open-tts-leaderboard) · 组织维护

**开源 TTS 模型评测脚本集，驱动 Hugging Face 上的 Open TTS 排行榜**

Open TTS Leaderboard 的配套代码库：通过 Hugging Face Jobs 以可复现方式对 TTS 模型运行评测，在 7 个数据集上按四个客观指标打分——用 Qwen3-ASR/Whisper/OmniASR 转录后计算 WER/CER（可懂度）、H200 上的 RTFx（速度）、WavLM 嵌入余弦相似度（说话人相似）、UTMOS 预测 MOS（自然度）。每个模型家族有独立评测文件夹，流程拆分为生成、转录、相似度、UTMOS 等独立 Job；Seed TTS 与 CV3 数据集因许可限制需用户自建私有副本。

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

- 基于 Hugging Face Jobs 的可复现评测流水线，评测耗时从数周降至数小时
- 覆盖 7 个评测数据集、110 种语言的语音克隆评测
- WER/CER、RTFx、SIM、UTMOS 四类客观指标
- 社区驱动的排行榜，各模型家族提供独立评测脚本目录

## 适用场景

- 提交或复现 TTS 模型在多个基准数据集上的评测结果
- 为自己的 TTS 模型搭建可复现的客观指标评测流程
- 按语言与指标对比开源 TTS 模型的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository contains the code for the Open TTS Leaderboard. The leaderboard is a Gradio Space that allows users 
> L5: Hugging Face Jobs are used to launch evaluations in a reproducible manner. Each model family contains its own model 
> L16: While human preference is the ultimate decider, **arenas cannot scale to keep up with the pace of TTS releases**. T

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/open-tts-leaderboard 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 29
    line [23, 25, 24, 25, 26, 27, 28, 28]
```

2026-12-03 23 → 2027-01-02 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `464cc50e11b1` · [字段定义](../../DATASET.md)*
