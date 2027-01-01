# Oathbreaker-AI/oathburn

⭐ 591 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Oathbreaker-AI/oathburn) · [官网](https://oathbreaker.ai) · 组织维护

**给本地 LLM 做自动去拒答/消融的免训练工具**

Oathburn 是 Heretic 的维护分支，通过 ARA 等修饰器与基于 Optuna 的 TPE 优化器，在不训练的前提下搜索最小化拒答率与 KL 散度的参数修改，自动生成 abliterated 模型；还可通过 scorer 插件定制目标行为（减少 sycophancy、缩短回复等）。以 pip 包分发，需 Python 3.11+ 与 PyTorch 2.6+，运行依赖较强的 GPU；同团队另提供 OpenAI 兼容的托管 API 与按任务计费的云端 GPU 代跑服务。与 Heretic 2.x 配置、插件、复现清单兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免训练自动 abliteration：默认消去拒答，100 轮试验后保存最优结果
- scorer 插件机制可自定义优化目标，支持多分数协同优化
- Heretic 2.x 的配置文件、插件、检查点与复现清单直接兼容
- 托管 OpenAI 兼容 API 与 Oathbreaker Cloud 按任务代跑

## 适用场景

- 在本地 GPU 上对开源模型做去拒答/去审查处理
- 通过配置文件批量调整模型的语气、长度等行为
- 无 GPU 时通过托管 API 直接调用已处理模型
- 从 Heretic 迁移继续原有消融工作流

## 场景标签

 · 领域:LLM 基础设施/模型修改

## 证据(README 行号)

> L12: ### Automatic abliteration and refusal removal for language models
> L14: **Oathburn removes refusals and censorship from LLMs automatically**, and can steer
> L231: Oathburn steers model behavior by optimizing one or more scores, which are

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathburn 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 118 --> 634
    line [161, 183, 205, 213, 302, 356, 394, 416, 449, 469, 482, 499, 512, 523, 527, 530, 537, 542, 550, 554, 560, 563, 568, 573, 579, 588, 591]
```

2026-12-03 161 → 2027-01-01 591（+430）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a47be1fc8d86` · [字段定义](../../DATASET.md)*
