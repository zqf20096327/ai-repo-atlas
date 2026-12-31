# HappyLite-AI/HL-Nano-Lite

⭐ 4 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/HappyLite-AI/HL-Nano-Lite) · [官网](https://huggingface.co/HappyLite1/HL-Nano-Lite) · 组织维护

**63.98M 从零训练的代码与数学推理小模型**

HL-Nano Lite 是 Happy Lite 发布的 63.98M 参数开源权重语言模型，从零预训练约 3.3B tokens（FineWeb-Edu、Cosmopedia-v2、CodeParrot-clean、FineMath-4+），再做 SFT，用于 Python 代码生成与简洁的分步数学推理。提供 Base 与 SFT 两版检查点，tokenizer 随权重打包，首次下载后可完全离线推理，Q4 约 35 MB。上下文窗口 2048 tokens，词表 32K，仅支持英文与 Python；README 标明复杂提示下可能出现事实幻觉与语法错误，基线安全微调不可防越狱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63.98M 参数从零训练，零蒸馏零权重克隆，Q4 约 35 MB
- 检查点捆绑 tokenizer 文件，首次下载后推理 100% 离线
- 提供 lm-evaluation-harness 0.4.13 九项基准标准化评测及去污染测试集原始输出
- 16 层、GQA 注意力、RoPE、2048 上下文窗口

## 适用场景

- 边缘设备与轻量本地环境下离线生成 Python 代码
- 分步数学推理的小模型研究实验
- sub-100M 级别语言模型的训练与评测对照

## 场景标签

`代码生成` `模型训练` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L16: **HL-Nano Lite** is a compact, **from-scratch** language model for Python code generation and concise step-by-step 
> L18: Built with zero distillation and zero weight cloning, HL-Nano Lite targets lightweight local inference, edge deploy
> L36: |**HumanEval** (`164`, pass@1)|0.61% (`1/164`)|**4.88%** (`8/164`)|**8.0× lift**|

## 星数曲线

```mermaid
xychart-beta
    title "HappyLite-AI/HL-Nano-Lite 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9d6375d04e44` · [字段定义](../../DATASET.md)*
