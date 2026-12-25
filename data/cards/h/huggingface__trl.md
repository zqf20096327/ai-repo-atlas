# huggingface/trl

⭐ 20,082 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/huggingface/trl) · [官网](http://hf.co/docs/trl) · 组织维护

**开发者用强化学习等方法后训练语言模型的库**

TRL 是基于 🤗 Transformers 构建的后训练（post-training）库，通过 SFTTrainer、GRPOTrainer、DPOTrainer、KTOTrainer、RewardTrainer 等 trainer 提供监督微调与偏好对齐算法；借助 Accelerate 支持从单 GPU 到多节点集群的 DDP/DeepSpeed/FSDP 分布式训练，集成 PEFT 做量化与 LoRA/QLoRA 训练，集成 Unsloth 加速内核；提供无需写代码的 CLI。Apache-2.0 许可，按 pip 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.6 天,年发版 35,465 位贡献者
- 涨星:近 1 天 **+8**(自 20261016 起算)
- 安装:pypi 包 `trl` 月下载 2,540,661

## 能力要点

- SFT/GRPO/DPO/KTO/Reward 等多种后训练 trainer
- AsyncGRPOTrainer 用 vLLM 服务器流式产出 rollout，生成与训练重叠
- CLI 免代码执行 SFT/DPO/KTO 训练
- 基于 Accelerate/PEFT/DeepSpeed 的分布式与低资源训练

## 适用场景

- 在自定义数据集上对语言模型做监督微调
- 用偏好数据（DPO/KTO）对模型做对齐后训练
- 训练用于 DeepSeek-R1 类流程的 GRPO 奖励驱动模型
- 不用写代码、通过命令行快速跑微调实验

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L20: TRL is a cutting-edge library designed for post-training foundation models using advanced techniques like Supervise
> L24: - **Trainers**: Various fine-tuning methods are easily accessible via trainers like `SFTTrainer`, `GRPOTrainer`, `A
> L31: - **Command Line Interface (CLI)**: A simple interface lets you fine-tune with models without needing to write code

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/trl 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 19804 --> 20107
    line [19829, 19841, 19847, 19851, 19863, 19874, 19888, 19896, 19902, 19905, 19912, 19923, 19946, 19952, 19968, 19981, 20001, 20017, 20027, 20033, 20041, 20044, 20054, 20059, 20063, 20072, 20082]
```

2026-11-26 19,829 → 2026-12-25 20,082（+253）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `13c054ed1f2b` · [字段定义](../../DATASET.md)*
