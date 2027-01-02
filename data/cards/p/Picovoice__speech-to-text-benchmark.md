# Picovoice/speech-to-text-benchmark

⭐ 699 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Picovoice/speech-to-text-benchmark) · [官网](https://picovoice.ai/) · 组织维护

**对多种语音转文本引擎做统一基准测试的框架**

由 Picovoice 维护的语音转文本（STT）基准测试框架：在 LibriSpeech、Common Voice、MLS、AISHELL-2 等数据集上评测 12 个引擎（含 Amazon Transcribe、Azure、Google、IBM Watson、OpenAI Whisper、Whisper.cpp、Vosk、Cheetah/Leopard、Paraformer 等）。指标包括 WER、CER、标点错误率、Core-Hour 计算效率、流式词输出延迟、峰值内存与模型体积，覆盖 10 种语言。在 Ubuntu 22.04 + Python 3.12 上开发测试，通过 pip 安装依赖并以 benchmark.py / benchmark_latency.py 命令行运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 12 个云端与本地 STT 引擎的统一评测
- 指标覆盖 WER/CER/标点错误率、Core-Hour、延迟、内存与模型体积
- 支持 8 个数据集与 10 种语言（含中/日/韩）
- 区分流式与非流式引擎并分别提供评测脚本

## 适用场景

- 比较云端与本地 STT 引擎在指定数据集上的准确率
- 评估流式转写引擎的词输出延迟
- 衡量本地引擎的计算效率与内存占用

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This repo is a minimalist and extensible framework for benchmarking different speech-to-text engines.
> L59: ## Engines
> L76: This benchmark has been developed and tested on `Ubuntu 22.04` with Python 3.12.

## 星数曲线

```mermaid
xychart-beta
    title "Picovoice/speech-to-text-benchmark 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-20", "2026-12-24", "2027-01-02"]
    y-axis "stars" 697 --> 701
    line [700, 699, 698, 699, 699]
```

2026-12-03 700 → 2027-01-02 699（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `06570267c2e3` · [字段定义](../../DATASET.md)*
