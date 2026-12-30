# DaoyuanLi2816/tracedistill

⭐ 85 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/DaoyuanLi2816/tracedistill) · 个人维护

**把教师 CoT 蒸馏为 LoRA 适配器的 Python 库**

从 NVIDIA Nemotron 推理挑战赛银牌方案（65/4182）中抽取的库：输入（问题、教师思维链、答案）三元组，训练出能逐步推理并输出可解析 \boxed{} 答案的 LoRA 适配器。关键机制包括严格格式契约、两阶段 Train→Nudge 调度、类型分层批处理与覆盖 Mamba-2/MoE 架构的 LoRA 目标选择；核心模块无 torch 依赖可单独单测，提供 CLI 一键配置运行，并以 golden test 与竞赛代码逐字节对齐。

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

- 两阶段 Train→Nudge 训练配方与类型分层 round-robin 批处理
- 严格 <think>…</think>\boxed{} 格式契约，答案与教师推理解耦
- 架构感知 LoRA 目标：覆盖 Mamba-2 SSM in_proj/out_proj 与 MoE 融合权重
- 核心功能 torch-free，可无 GPU 导入与单元测试

## 适用场景

- 把教师模型的思维链蒸馏进小型模型并保持答案可解析
- 在无法运行代码的评测任务上训练步骤化推理模型
- 复现 Kaggle 竞赛获奖训练配置

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L19: Give it `(problem, teacher chain-of-thought, answer)` triples and it trains a LoRA adapter
> L54: ## Install
> L92: One YAML config drives an end-to-end run (load base model → architecture-aware LoRA →

## 星数曲线

```mermaid
xychart-beta
    title "DaoyuanLi2816/tracedistill 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 84 --> 86
    line [85, 85]
```

2026-12-01 85 → 2026-12-30 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `dda5a860540c` · [字段定义](../../DATASET.md)*
