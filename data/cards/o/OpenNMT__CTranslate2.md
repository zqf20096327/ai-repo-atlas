# OpenNMT/CTranslate2

⭐ 4,809 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/OpenNMT/CTranslate2) · [官网](https://opennmt.net/CTranslate2) · 组织维护

**Transformer 模型的 C++/Python 高效推理引擎**

C++ 与 Python 库，为 Transformer 模型提供 CPU 和 GPU 上的推理运行时，通过自定义 runtime 实施量化、层融合、批重排等优化以降低内存占用。支持编码器-解码器、仅解码器、仅编码器、TTS、VAD 五类模型，并提供从 OpenNMT-py/tf、Fairseq、Marian、Transformers 等框架转换模型的转换器。项目面向生产环境，承诺向后兼容；模型需先转换为优化格式方可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 FP16/BF16/INT16/INT8/INT4(AWQ) 多种量化精度
- 支持 x86-64 与 AArch64/ARM64，集成 Intel MKL、oneDNN、OpenBLAS、Ruy、Apple Accelerate 后端
- 支持张量并行将大模型拆分到多 GPU 推理
- 提供 Python 与 C++ 双语言 API，依赖少

## 适用场景

- 部署机器翻译模型到生产环境并降低资源占用
- 在 CPU 或 GPU 上运行 Llama/Mistral/GPT-2 等生成模型
- 配合 faster-whisper 做语音转录推理
- 将 OpenNMT、Transformers 等框架训练的模型转换后加速推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: CTranslate2 is a C++ and Python library for efficient inference with Transformer models.
> L7: The project implements a custom runtime that applies many performance optimization techniques such as weights quanti
> L37: * **Simple integration** The project has few dependencies and exposes simple APIs in Python and C++ to cover most i

## 星数曲线

```mermaid
xychart-beta
    title "OpenNMT/CTranslate2 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4763 --> 4813
    line [4767, 4769, 4773, 4774, 4777, 4778, 4780, 4782, 4784, 4789, 4790, 4791, 4792, 4795, 4797, 4799, 4801, 4802, 4806, 4808, 4809]
```

2026-11-27 4,767 → 2026-12-26 4,809（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3fa64f800f6a` · [字段定义](../../DATASET.md)*
