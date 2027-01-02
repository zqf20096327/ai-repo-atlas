# ForgeOpus/ModelForge

⭐ 16 · Python · BSD-3-Clause · 推送 2026-11-15 · [GitHub](https://github.com/ForgeOpus/ModelForge) · 个人维护

**本地 GPU 上免代码微调开源 LLM 的工具包**

ModelForge 读取本机 GPU 信息，估算可容纳的模型大小，按目标选择训练方案并在浏览器界面中展示推理过程后启动训练。支持 SFT、DPO、GRPO 三类训练及摘要、抽取式问答的原生训练器，自动在 full fine-tuning、LoRA、QLoRA（8-bit/4-bit）间选择，多卡默认数据并行并在显存不足时切换 FSDP。提供浏览器控制台、终端向导与 Notebook 三种接口，支持 TensorBoard 日志、断点续训与在线 Playground 对话。训练需 NVIDIA GPU with CUDA；Apple Silicon 与 CPU 仅适合小模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 VRAM 与逐参数开销自动选择 full/LoRA/QLoRA 训练策略
- 支持 SFT、DPO、GRPO 及摘要/抽取式 QA 原生训练器
- 多 GPU 默认数据并行，必要时自动切换 FSDP
- 浏览器、终端、Notebook 三种接口与 Playground 在线对话

## 适用场景

- 在本地 GPU 上微调开源 LLM 而不写训练代码
- 在远程服务器上通过终端向导发起训练
- 在 Jupyter/Colab 中跑一轮微调实验

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L13: Hardware-aware fine-tuning for open models from the Hugging Face Hub, with browser, terminal and notebook interface
> L15: ModelForge reads your GPUs, works out how large a model fits, picks a training recipe for your goal, and runs it wh
> L19: - **Hardware-aware planning.** Total VRAM, the strategy's memory overhead and a per-parameter cost set a ceiling on

## 星数曲线

```mermaid
xychart-beta
    title "ForgeOpus/ModelForge 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0f90a1f47a3a` · [字段定义](../../DATASET.md)*
