# dermatologist/genomic-tokenizer

⭐ 14 · Python · MPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/dermatologist/genomic-tokenizer) · [官网](https://www.biorxiv.org/content/10.1101/2025.04.02.646836v1) · 个人维护

**面向 DNA 序列的生物学驱动分词器（Python 库）**

为 DNA 序列提供符合分子生物学中心法则的分词器，以标准 tokenizer 接口嵌入 HuggingFace transformer 生态。算法流程：识别起始密码子 ATG，从其开始按 3 个碱基切分密码子，同义密码子归并为同一 token，终止密码子转为 [SEP]。可用于在 DNA 序列上预训练 transformer 基础模型。通过 PyPI 安装，也可从仓库安装最新版本，作者请求使用者引用并附预印本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 ATG 起始密码子按密码子（3 碱基）切分序列
- 同义密码子归并为同一 token，终止密码子转为 [SEP]
- 输出兼容 HuggingFace transformer 的标准 tokenizer 接口
- 可用于在 DNA 序列上预训练基础 transformer 模型

## 适用场景

- 为 DNA 大语言模型的预训练准备生物学驱动的分词
- 在生物信息学流程中把 DNA 序列转成模型输入 token

## 场景标签

 · 领域:生物信息学/基因组学

## 证据(README 行号)

> L7: This is a tokenizer for DNA :chains: that aligns with the central dogma of molecular biology. The Genomic Tokenizer 
> L39: * Identify the first occurrence of the start codon `ATG`.

## 星数曲线

```mermaid
xychart-beta
    title "dermatologist/genomic-tokenizer 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9b7154d1d6b6` · [字段定义](../../DATASET.md)*
