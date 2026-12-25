# bitsandbytes-foundation/bitsandbytes

⭐ 8,581 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/bitsandbytes-foundation/bitsandbytes) · [官网](https://huggingface.co/docs/bitsandbytes/main/en/index) · 组织维护

**面向 PyTorch 用户降低大模型显存占用的 k-bit 量化库**

PyTorch 生态的量化库，提供三类功能：8-bit 分块量化优化器、LLM.int8() 8-bit 推理量化、QLoRA 4-bit 训练量化，对外暴露 bitsandbytes.nn 的 Linear8bitLt/Linear4bit 与 bitsandbytes.optim 模块。面向在有限显存下推理与训练大语言模型的开发者。覆盖 Linux/Windows/macOS，支持 NVIDIA/AMD/Intel GPU 及 CPU 后端，通过 pip 安装，MIT 许可，附 QLoRA、LLM.int8() 与 8-bit 优化器三篇论文的引用条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8-bit 优化器：分块量化，以低显存成本保持 32-bit 性能
- LLM.int8()：向量级量化加 16-bit 矩阵乘处理离群值
- QLoRA：4-bit 量化模型加可训练 LoRA 权重实现训练
- 提供 nn.Linear8bitLt/Linear4bit 与 optim 量化原语

## 适用场景

- 显存不足以运行全精度模型时做 8-bit 推理
- 单卡上对量化模型执行 QLoRA 微调
- 用 8-bit 优化器降低训练显存占用

## 场景标签

`模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L9: `bitsandbytes` enables accessible large language models via k-bit quantization for PyTorch. We provide three main fe
> L15: The library includes quantization primitives for 8-bit & 4-bit operations, through `bitsandbytes.nn.Linear8bitLt` a

## 星数曲线

```mermaid
xychart-beta
    title "bitsandbytes-foundation/bitsandbytes 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 8547 --> 8584
    line [8550, 8554, 8557, 8558, 8560, 8562, 8563, 8565, 8564, 8563, 8564, 8565, 8567, 8569, 8571, 8574, 8575, 8576, 8578, 8579, 8580, 8581]
```

2026-11-26 8,550 → 2026-12-25 8,581（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d81ced9e73ed` · [字段定义](../../DATASET.md)*
