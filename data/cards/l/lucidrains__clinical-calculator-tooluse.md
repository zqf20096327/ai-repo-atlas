# lucidrains/clinical-calculator-tooluse

⭐ 317 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lucidrains/clinical-calculator-tooluse) · 个人维护

**训练开源 LLM 从病史调用临床计算器的实验代码库**

lucidrains 发布的研究性代码库：以 GRPO / S-GRPO 强化学习及进化策略（CMA-ES / ES，经 x-evolution）微调开源模型（示例为 Qwen3-4B），使其根据患者病史与检验数据正确选择并调用临床计算器工具（Wells 标准、FENa、FIB-4 等），在 ncbi/MedCalc-Bench-v1.2 上给出 held-out 测试指标与复现脚本。面向研究者复现与扩展实验；以 Python 包形式安装，训练脚本通过 uv / torchrun 运行。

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

- 提供 wells_criteria_pe、fena、fib4 等临床计算器函数的 Python 接口
- GRPO / S-GRPO 训练脚本可复现 MedCalc-Bench 上的最优运行
- 支持 x-evolution 的 CMA-ES / ES 无梯度微调与 torchrun 多进程运行
- 附 held-out 测试（n=160）的工具选择、工具得分与最终得分指标表

## 适用场景

- 复现开源 LLM 学会临床计算器工具调用的训练实验
- 在医学计算基准上评测强化学习/进化策略微调效果
- 调用 Python 接口直接计算 Wells 标准、FENa、FIB-4

## 场景标签

`模型评测` `微调` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L1: Explorations into training LLMs with GRPO / S-GRPO to use clinical calculators from patient history and labs, using 
> L19: ## GRPO / S-GRPO Training

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/clinical-calculator-tooluse 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 315 --> 318
    line [316, 317, 317]
```

2026-11-27 316 → 2026-12-26 317（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e7e1c3cc346b` · [字段定义](../../DATASET.md)*
