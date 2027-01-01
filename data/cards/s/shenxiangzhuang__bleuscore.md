# shenxiangzhuang/bleuscore

⭐ 13 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/shenxiangzhuang/bleuscore) · [官网](http://mathewshen.me/bleuscore/) · 个人维护

**给 NLP 开发者的 Rust 高速 BLEU 评分计算库**

用 Rust 实现的 BLEU 评分计算库，提供 Python、Rust 和 JavaScript/WebAssembly 三种发行形态。核心机制包括单遍 LUT + SWAR 13a 分词器、位集 n-gram 匹配与 Rayon 分块并行并释放 Python GIL；与 Hugging Face evaluate 和 sacrebleu 的 ref_len_method 两种口径位级一致（< 1.2e-16），可作为 HF evaluate 的直接替换。MIT 许可，附 WebAssembly 在线演示与基准测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Python / Rust / JavaScript(WASM) 三平台发行
- 两种 ref_len_method 口径与 HF evaluate、sacrebleu 位级一致
- 零分配 Rust 引擎：SWAR 13a 分词、u64 位掩码 n-gram 匹配、Rayon 并行
- 基准测试在 1K–1M 真实 WMT 句对上进行，CI 中按 PR 跑基准

## 适用场景

- 机器翻译评测流程中计算 BLEU 分数并替换 HF evaluate
- 大规模语料的 BLEU 批量评分加速
- 在浏览器/JS 环境通过 WASM 计算 BLEU

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: An extremely fast BLEU score calculator written in Rust — up to **142× faster** than Hugging Face `evaluate` and **
> L19: - 🎯 **Bit-exact parity (`< 1.2e-16`)**: Supports both `ref_len_method="shortest"` (Hugging Face `evaluate`) and `"c
> L21: - 📦 **Multi-platform**: Available for Python (`bleuscore`), Rust (`bleuscore`), and JavaScript/WebAssembly (`bleusc

## 星数曲线

```mermaid
xychart-beta
    title "shenxiangzhuang/bleuscore 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5d708f8da99d` · [字段定义](../../DATASET.md)*
