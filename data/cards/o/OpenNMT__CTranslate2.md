# OpenNMT/CTranslate2

⭐ 4,806 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/OpenNMT/CTranslate2) · [官网](https://opennmt.net/CTranslate2) · 组织维护

**面向开发者的高效 Transformer 模型推理引擎（C++/Python）**

C++ 与 Python 库，提供针对 Transformer 模型的自定义推理运行时，通过权重量化、层融合、批次重排等优化在 CPU 与 GPU 上加速并降低内存占用。支持编码器-解码器、仅解码器、仅编码器及 TTS 模型；兼容模型需先转换为优化格式，内置 OpenNMT-py/tf、Fairseq、Marian、OPUS-MT、Transformers 等框架的转换器。面向生产环境，提供向后兼容保证；模型支持 FP16/BF16/INT16/INT8/INT4 量化，磁盘占用可缩小约 4 倍。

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

- 自定义推理运行时：量化（FP16/BF16/INT16/INT8/AWQ INT4）、层融合、批次重排等优化
- 多 CPU 后端（Intel MKL、oneDNN、OpenBLAS、Ruy、Apple Accelerate）与运行时自动指令集分派
- 支持 GPU 张量并行分布式推理与并行/异步批次执行
- 提供 Python 与 C++ API，依赖较少，含模型转换器

## 适用场景

- 在生产环境部署翻译或文本生成模型并降低资源占用
- 将 OpenNMT/Fairseq/Marian/Transformers 训练的模型转换为优化格式后推理
- 在 CPU 与多种 GPU（CUDA/ROCm/Apple Silicon）上运行 Transformer 模型
- 对超大模型拆分到多 GPU 做分布式推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: CTranslate2 is a C++ and Python library for efficient inference with Transformer models.
> L7: The project implements a custom runtime that applies many performance optimization techniques such as weights quanti

## 星数曲线

```mermaid
xychart-beta
    title "OpenNMT/CTranslate2 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4758 --> 4810
    line [4762, 4766, 4767, 4769, 4773, 4774, 4777, 4778, 4780, 4782, 4784, 4789, 4790, 4791, 4792, 4795, 4797, 4799, 4801, 4802, 4806]
```

2026-11-25 4,762 → 2026-12-24 4,806（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `66760af8c1bb` · [字段定义](../../DATASET.md)*
