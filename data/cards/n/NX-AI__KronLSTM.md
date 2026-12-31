# NX-AI/KronLSTM

⭐ 67 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/NX-AI/KronLSTM) · 组织维护

**给研究者的长上下文线性注意力模型 KronLSTM 及其 Triton 核实现**

论文《Kronecker Delta Rule for Long Context Linear Attention》的官方实现：提供 PyTorch 层、Triton chunkwise/recurrent 核与可选 TileLang 扫描，兼容 flash-linear-attention（fla）框架并注册到 transformers Auto 类，附带 4 个 1.5B 预训练模型（8K/32K 上下文，含滑动窗口注意力混合版本）。git clone + pip 源码安装，覆盖原 FLA 发行名。限制：头维 16-256、chunk 长度固定 64、无上下文并行。MIT 许可，仅测试过 H100/A100。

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

- Triton 核实现 chunkwise gated delta rule，兼容 fla 框架
- Hugging Face Hub 提供 4 个 1.5B/100B tokens 预训练语言模型
- H100 上可选 TileLang 扫描加速长序列小批量场景
- 通过 transformers Auto 类直接加载预训练模型推理

## 适用场景

- 复现论文中 Kronecker delta rule 的长上下文线性注意力实验
- 在 fla 框架中用 KronLSTM 层搭建自己的语言模型
- 下载预训练 1.5B 模型做长文本生成测试
- 对比 chunk_kronlstm 与 chunk_gdn2/chunk_kda 的基准性能

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: Triton kernels, optional TileLang scans for H100, and a PyTorch layer for KronLSTM, from the paper *Kronecker Delta 
> L26: The paper's language models, each trained on 100B tokens with the Llama-2 tokenizer, are on the Hugging Face Hub:

## 星数曲线

```mermaid
xychart-beta
    title "NX-AI/KronLSTM 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-28", "2026-12-31"]
    y-axis "stars" 64 --> 68
    line [65, 66, 67, 67]
```

2026-12-01 65 → 2026-12-31 67（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e9410f780c1a` · [字段定义](../../DATASET.md)*
