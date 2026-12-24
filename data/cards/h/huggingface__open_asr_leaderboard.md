# huggingface/open_asr_leaderboard

⭐ 296 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/huggingface/open_asr_leaderboard) · 组织维护

**面向研究者的 ASR 模型多基准评测排行榜代码库**

托管于 hf-audio/open_asr_leaderboard Gradio Space 的评测代码库，用于在多数据集上比较 ASR 模型准确率（WER/CER 与 CTEM 实体恢复分）。评测覆盖英文短音频 9 个数据集、长音频（Earnings21/22、CORAAL）、多语言基准（FLEURS、MCV、MLS、AISHELL-1 等）与私有测试集。评测通过 Hugging Face Jobs 在固定硬件的 Docker 镜像中运行以保证可复现，每个模型家族使用独立镜像，本地可用 Docker 拉取镜像或按家族 requirements 运行。提交模型通过 PR 流程。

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

- 多基准评测：英文短/长音频、多语言、CTEM 实体恢复与私有测试集
- 基于 Hugging Face Jobs 的可复现评测（固定硬件 Docker 镜像，每模型家族独立镜像）
- 长音频按 Silero VAD 切块并做会话级拼接打分
- benchmark_fitting 工具检测模型对测试集转写的过拟合

## 适用场景

- 提交自己的 ASR 模型参与公开基准评测
- 对比不同模型在多语言/长音频场景的 WER 表现
- 本地复现或扩展某个模型家族的评测流程

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository contains the code for the Open ASR Leaderboard. The leaderboard is a Gradio Space that allows users 
> L30: English short-form, English long-form, and multilingual evaluations use Hugging Face Jobs to guarantee reproducibil

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/open_asr_leaderboard 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 286 --> 297
    line [287, 288, 289, 290, 291, 292, 294, 295, 296, 296]
```

2026-11-25 287 → 2026-12-24 296（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c54af8b15bc4` · [字段定义](../../DATASET.md)*
