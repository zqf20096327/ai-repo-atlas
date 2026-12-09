# Morrowmake/fitq

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Morrowmake/fitq) · 组织维护

**面向 LLM 权重的开放 trellis 量化格式与转换工具**

FITQ 是一个开放的、与推理引擎无关的模型权重格式规范（v1，CC BY 4.0），针对稠密与 MoE 大语言模型。仓库包含：格式规范文档、C99 规范参考解码器与校验器、独立 Python+NumPy 读取器、一致性测试向量，以及 Apache-2.0 的 `fitq` Python 转换器（含多架构 CUDA trellis 编码器），可将 Hugging Face 稠密/MoE 模型量化为 `.fitq` 文件。格式特性包括无查找表解码、直接 INT8 输出、按层混合位宽（2.0–6.0 bpw）与 SHA-256 完整性校验。推理内核目前仅在 NVIDIA Ampere 上完成硬件调优，其余后端未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 开放格式规范 + C99/Python 参考解码器 + 一致性测试向量
- fitq 转换器支持 Hugging Face 稠密与 MoE 模型、多 GPU 分片、按敏感度分配位宽
- 7 种 trellis 码型（t2–t6）每步仅用 32 位整数运算解码 4 个 INT8 权重
- 文件内嵌 SHA-256 摘要、签名与 config/tokenizer/LICENSE 字节级校验

## 适用场景

- 把本地 Hugging Face 模型量化为低位宽 .fitq 权重文件
- 为推理引擎实现 FITQ 格式解码时对照规范向量做一致性测试
- 评估量化后模型相对 BF16 参考的 KL 散度与准确率

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: **FITQ** is an open, engine-agnostic, hardware-portable weight format for large dense and Mixture-of-Experts (MoE) 
> L14: This repository contains the complete **FITQ** format specification, normative C99 reference decoder and test-vecto
> L68: |**FITQ Converter (`fitq plan \|quantize \|eval \|drafter \|verify`)**|**Released & tested**|Open-source Apache-2.0

## 星数曲线

```mermaid
xychart-beta
    title "Morrowmake/fitq 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 18 --> 47
    line [20, 35, 38, 41, 45]
```

2026-12-04 20 → 2026-12-09 45（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `eee1dc283342` · [字段定义](../../DATASET.md)*
