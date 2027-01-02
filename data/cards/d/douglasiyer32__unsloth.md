# douglasiyer32/unsloth

⭐ 675 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/douglasiyer32/unsloth) · [官网](https://douglasiyer32.github.io/unsloth/) · 个人维护

**Windows 低显存环境微调 LLM 的参考文档页**

本仓库是 Unsloth 在 Windows 10/11 上的参考页面，面向在单张 12GB 消费级显卡上微调 7B/8B 模型的个人用户。内容以访谈形式描述典型工作流：用 FastLanguageModel 以 4-bit 加载基座模型、通过 get_peft_model 挂载 LoRA、迭代超参数训练、经 save_pretrained_merged 合并权重或导出 GGUF 供 llama.cpp 使用。Unsloth 本体由 Unsloth AI 项目维护，MIT 许可；Windows 支持依赖 PyTorch、Triton 与 CUDA 组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4-bit 加载与 LoRA 微调流程，适配 12GB 消费级显卡
- 支持 Alpaca/ShareGPT 格式数据集与 packing 选项
- 导出 GGUF 供 llama.cpp 本地运行，或合并为 16-bit 权重
- 提供 Windows 安装器入口与在线参考页

## 适用场景

- 在 Windows 单卡上微调 7B/8B 开源模型
- 用小型自建数据集做领域适配并本地运行
- 导出 GGUF 交付给 llama.cpp 部署

## 场景标签

`教程课程` `微调` · 领域:学习与行业

## 证据(README 行号)

> L1: Unsloth - Low VRAM LLM Fine-Tuning for Windows 10/11
> L19: The user is a solo ML tinkerer who fine-tunes 7B and 8B models on a single 12GB consumer card, then runs them local
> L25: A LoRA run on a small instruction set, usually a custom JSONL the user assembled that weekend. `UnslothTrainer` tak

## 星数曲线

```mermaid
xychart-beta
    title "douglasiyer32/unsloth 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 633
    line [45, 182, 258, 367, 433, 500, 571, 580, 580]
```

2026-12-24 45 → 2027-01-02 580（+535）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1896f498368e` · [字段定义](../../DATASET.md)*
