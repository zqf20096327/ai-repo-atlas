# lucidrains/clinical-calculator-tooluse

⭐ 316 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/lucidrains/clinical-calculator-tooluse) · 个人维护

**训练开源 LLM 从病史调用临床计算器的研究库**

探索用 GRPO / S-GRPO 强化学习方法训练开源模型（如 Qwen3-4B）根据患者病史与检验数据调用临床计算器（Wells 标准、FENa、FIB-4 等）。提供 pip 可安装的 Python 包，内含临床计算函数可直接调用；附 GRPO 训练脚本，可在 MedCalc-Bench 数据集上复现实验，并给出 held-out 测试集上 zero-shot 与训练后模型的工具选择与得分对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 wells_criteria_pe、fena、fib4 等临床计算函数，可 pip 安装后直接调用
- 提供 GRPO / S-GRPO 训练脚本，基于 Qwen/Qwen3-4B 复现实验
- 在 MedCalc-Bench v1.2 held-out 测试集（n=160）给出 Valid Calls、Tool Selection、Tool Score 等指标
- 使用开源模型，不依赖闭源 API

## 适用场景

- 研究 LLM 医疗计算场景的工具调用训练方法
- 复现 GRPO / S-GRPO 在临床计算基准上的训练结果
- 在 Python 中直接调用 Wells 标准、FENa、FIB-4 等临床计算函数

## 场景标签

`强化学习` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: Explorations into training LLMs with GRPO / S-GRPO to use clinical calculators from patient history and labs, using 
> L19: ## GRPO / S-GRPO Training
> L32: Held-out `ncbi/MedCalc-Bench-v1.2` test (`n = 160`):

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/clinical-calculator-tooluse 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 315 --> 317
    line [316, 316]
```

2026-11-22 316 → 2026-12-21 316（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f90ed9c59711` · [字段定义](../../DATASET.md)*
