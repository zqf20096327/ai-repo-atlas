# Mattral/rlpost

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Mattral/rlpost) · 个人维护

**从零实现的 LLM 后训练库：SFT、奖励模型、PPO、DPO**

语言模型后训练代码库，覆盖 SFT、Bradley-Terry 奖励模型、PPO（GAE、clipped 策略损失、逐 token KL 估计器 k1/k2/k3）与 DPO 四种训练流程。提供 4 个 Typer CLI 命令，--tiny 模式用内置 tiny Llama 在 CPU 上训练、不下载模型；非 tiny 路径接受 --model 与 --dataset（如 Qwen2.5-0.5B-Instruct 与 HH-RLHF）。DPO 损失与 TRL 1.17.1 做了数值对齐测试，README 声明仅做 CPU 单元测试、无 GPU 基准。License 为 Apache 2.0，要求 Python 3.11+。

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

- 实现 SFT、奖励模型、PPO、DPO 四条训练管线，含 checkpoint/resume
- DPO 损失与 TRL 1.17.1 数值对齐（误差在 1e-6 量级）
- --tiny 路径在 CPU 上训练内置模型，无需下载
- run.json 记录 git SHA、库版本、设备与数据集等溯源信息

## 适用场景

- 学习 RLHF 后训练各环节的实现细节
- 在自己的 HF 模型与偏好数据集上运行 DPO/PPO 训练
- 对照 TRL 检验 DPO 损失的数值一致性

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: Code for language-model post-training: supervised fine-tuning, a reward model, PPO, and DPO.
> L65: Parity is against TRL 1.17.1 `DPOTrainer._compute_loss` (`loss_type` sigmoid, `label_smoothing` 0). That method sum
> L104: python -m rlpost.cli train-sft --tiny --steps 2 --output-dir ./outputs/sft-tiny

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/rlpost 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-22"]
    y-axis "stars" 25 --> 29
    line [28, 26, 27, 28, 27, 27]
```

2026-11-23 28 → 2026-12-22 27（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `21f2dc46bd31` · [字段定义](../../DATASET.md)*
