# Mattral/rlpost

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Mattral/rlpost) · 个人维护

**LLM 后训练算法库：SFT/奖励模型/PPO/DPO 从零实现**

以 Python 包形式实现语言模型后训练四类算法：SFT、Bradley-Terry 奖励模型、PPO 与 DPO，各含独立 trainer 与 Typer CLI 命令。提供 --tiny 路径在 CPU 上训练内置 tiny Llama，不下载模型；支持 checkpoint 写入与跨进程恢复的一致性校验。DPO 损失与 TRL 1.17.1 做了数值对齐测试。限制：默认 CLI 路径仅覆盖 --tiny，非 tiny 命令退出非零；README 记录尚无 GPU 基准与覆盖率数据，train.py 不可用。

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

- SFT、奖励模型、PPO、DPO 四个独立 trainer 与四个 CLI 命令
- --tiny 路径在 CPU 训练 tiny Llama，不下载模型
- DPO 损失与 TRL 1.17.1 对齐测试，误差在 1e-6/1e-5 内
- 支持 checkpoint 写入与跨进程 resume 的权重一致性校验

## 适用场景

- 在 CPU 上学习和验证 RLHF/SFT/DPO 训练流程
- 对照 TRL 实现核对 DPO/PPO 损失数值行为
- 基于该代码库继续搭建自己的后训练管线

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: Code for language-model post-training: supervised fine-tuning, a reward model, PPO, and DPO.
> L41: |`src/rlpost/cli.py`|Four Typer commands. Each `--tiny` path trains on CPU. See below.|

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/rlpost 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-21"]
    y-axis "stars" 25 --> 29
    line [28, 26, 27, 28, 27, 27]
```

2026-11-22 28 → 2026-12-21 27（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9b9aa536de7f` · [字段定义](../../DATASET.md)*
