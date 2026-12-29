# chaochavez6098/llama-factory

⭐ 440 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/chaochavez6098/llama-factory) · [官网](https://chaochavez6098.github.io/llama-factory/) · 个人维护

**面向 ML 工程师的 Llama Factory Windows 微调参考页**

该仓库不是 Llama Factory 本体，而是一个托管在 GitHub Pages 的参考页面，以访谈/工作流形式记录契约 ML 工程师如何用 Llama Factory 在 Windows 双 GPU 工作站上执行 SFT、DPO 与 LoRA 合并导出。内容覆盖 YAML 配置驱动训练、Web UI 数据集检查、llamafactory-cli train/export 命令、DeepSpeed 多卡训练经验与 checkpoint 管理建议。许可证标注为 MIT，版本 v1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以问答访谈形式整理 SFT→DPO→export 的实际工作流
- 记录 llamafactory-cli train 与 export 的命令行用法
- 包含 Web UI、LoRA rank、DeepSpeed 等主题的经验条目

## 适用场景

- 在 Windows 多 GPU 环境下查阅 Llama Factory 微调流程参考
- 了解从 YAML 模板起步到交付合并模型的完整交付习惯
- 新人上手前快速浏览训练配置与 checkpoint 管理要点

## 场景标签

`教程课程` `微调` · 领域:学习与行业

## 证据(README 行号)

> L1: Llama Factory - Multi-GPU LLM Fine-Tuning Toolkit for Windows 10/11
> L9:  🧰 Run the Setup
> L59: Llama Factory is an open source project maintained by its own contributors. Model weights, tokenizers, and training

## 星数曲线

```mermaid
xychart-beta
    title "chaochavez6098/llama-factory 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10 --> 479
    line [49, 185, 263, 373, 440, 440]
```

2026-12-24 49 → 2026-12-29 440（+391）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cd4cc0edf99a` · [字段定义](../../DATASET.md)*
