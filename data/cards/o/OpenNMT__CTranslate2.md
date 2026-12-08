# OpenNMT/CTranslate2

⭐ 4,784 · C++ · MIT · 推送 2026-12-07 · [GitHub](https://github.com/OpenNMT/CTranslate2) · [官网](https://opennmt.net/CTranslate2) · 组织维护

**面向开发者的 Transformer 模型 CPU/GPU 推理引擎**

C++/Python 库，提供自定义运行时，通过权重量化、层融合、批重排等优化加速 Transformer 模型推理并降低内存占用。支持 encoder-decoder、decoder-only、encoder-only 及 TTS 模型，附多框架模型转换器。模型需先转换为优化格式；量化最高可缩至原 1/4 体积。项目面向生产环境，提供向后兼容保证；CPU 支持 x86-64 与 ARM64 多后端，GPU 支持 NVIDIA CUDA、AMD ROCm 与 Apple Metal（实验性），支持张量并行分布式推理。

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

- 自定义运行时：量化（FP16/BF16/INT16/INT8/INT4-AWQ）、层融合、批重排等优化
- 支持 x86-64/ARM64 多 CPU 后端与运行时自动指令集分发
- 附 OpenNMT-py/tf、Fairseq、Marian、Transformers 等框架的模型转换器
- 支持多 GPU/CPU 并行异步执行与张量并行

## 适用场景

- 在生产环境部署翻译或文本生成模型并降低内存占用
- 将 OpenNMT、Fairseq、Transformers 训练的模型转换为优化格式后推理
- 在 CPU 或低端资源环境下运行 Whisper 转录
- 将大模型切分到多 GPU 进行分布式推理

## 场景标签

`语音识别` `推理引擎` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L5: CTranslate2 is a C++ and Python library for efficient inference with Transformer models.
> L7: The project implements a custom runtime that applies many performance optimization techniques such as weights quanti
> L25: The project is production-oriented and comes with backward compatibility guarantees, but it also includes experimen

## 星数曲线

```mermaid
xychart-beta
    title "OpenNMT/CTranslate2 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4735 --> 4786
    line [4739, 4748, 4750, 4749, 4750, 4751, 4753, 4755, 4757, 4756, 4758, 4761, 4762, 4766, 4767, 4769, 4773, 4774, 4777, 4778, 4780, 4782, 4782]
```

2026-11-08 4,739 → 2026-12-08 4,782（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `00fb3c52ce39` · [字段定义](../../DATASET.md)*
