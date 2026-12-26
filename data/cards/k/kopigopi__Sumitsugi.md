# kopigopi/Sumitsugi

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/kopigopi/Sumitsugi) · [官网](https://huggingface.co/kopigopi/Sumitsugi-394M) · 个人维护 · 中文 README

**日语 OCR 文本纠错的 ModernBERT 掩码恢复模型与训练代码**

基于 ModernBERT 的日语 OCR 文本恢复项目：将不确定的字符替换为 <mask>，模型依据上下文预测应填入的 token 并输出候选概率，可与 OCR 引擎的视觉分数结合使用。提供 394M 参数的 FP32 safetensors 检查点、对齐与训练代码、掩码跨度评测脚本，以及 84 页 OCR 开发集上的评测结果（top-1 62.15%）。模型可在 CPU 上用 PyTorch 与 Transformers 运行，训练使用单个 TPU v5e。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 ModernBERT 的 394M 掩码语言模型，输出多候选及概率
- 提供对齐、采样、训练、评测全套脚本与 Windows 对齐实现
- 单次前向并行给所有 mask 位置打分
- 公开评测数据：span 精确匹配 60.21%，相邻替换恢复 48.48%

## 适用场景

- 对扫描件的日语 OCR 结果做候选字词恢复
- 结合人工比对或 OCR 视觉分数确定原始写法
- 为其他语言的 OCR 文本恢复复用训练流程

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L18: **Sumitsugi ranks corrections for Japanese OCR text.** Replace an uncertain token with `<mask>`. The model uses the
> L25: On 84 OCR development pages with known substitution locations, Sumitsugi recovered **62.15%** of masked tokens on i

## 星数曲线

```mermaid
xychart-beta
    title "kopigopi/Sumitsugi 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8beeca750330` · [字段定义](../../DATASET.md)*
