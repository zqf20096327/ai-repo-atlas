# ambujone/frugl

⭐ 20 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ambujone/frugl) · [官网](https://ambujone.github.io/frugl/) · 个人维护

**在本地电脑上训练自己的小 LLM：无需云 GPU 或 API key**

frugl 是一个用于在本地训练小型语言模型的编程语言与编译器：用户提供 CSV/JSONL/文本文件夹，frugl new 生成训练任务文件，frugl train 训练（含 LoRA、GRPO），frugl chat 对话，frugl serve 提供兼容 OpenAI API 的本地接口。核心机制是编译器在训练前计算内存占用（frugl fit），训练数据不离开本机。支持 brew 安装，Mac/Ubuntu/Windows 可运行，提供 Colab 免费笔记本与 air-gapped 训练流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单一文件描述整个模型，训练前预知内存占用（frugl fit）
- frugl serve 提供兼容 OpenAI API 的本地端点（127.0.0.1:8080/v1）
- 支持 LoRA 微调与 GRPO 奖励训练
- 支持无网络（air-gapped）环境训练与推理

## 适用场景

- 在自己的 Mac 上用几十条样本训练文本分类或字段抽取模型
- 把重复调用交给本地小模型以减少 API 账单
- 在无外网的银行/医院内网环境训练和使用模型
- 让编码 agent 通过 frugl skill 自动完成训练与测试

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L52: - **Under it is a compiler.** You write the whole model in one file
> L22: brew install ambujone/tap/frugl
> L146: frugl serve HuggingFaceTB/SmolLM2-135M-Instruct

## 星数曲线

```mermaid
xychart-beta
    title "ambujone/frugl 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 4 --> 21
    line [5, 9, 10, 14, 16, 18, 19, 20, 20]
```

2026-12-13 5 → 2026-12-30 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8d7270903425` · [字段定义](../../DATASET.md)*
