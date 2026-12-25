# DaoyuanLi2816/pairjudge

⭐ 172 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/DaoyuanLi2816/pairjudge) · [官网](https://daoyuanli2816.github.io/pairjudge/) · 个人维护

**给偏好标注/RLHF 数据构建者的成对 LLM 评判库**

Python 库与 CLI：输入一条 prompt 和两个回答，输出 A/B/tie 概率、内容保留诊断与可选的双顺序对照。核心机制包括预算感知的多轮 packing（balanced_v2 显式记录截断与丢弃轮次）、交换式位置偏差校正（A/B 双序评分取平均）、三类训练与软标签蒸馏（CE/KL 损失）。内置 0.5B 示例模型基于 Qwen2.5-0.5B-Instruct 微调，支持 CPU 推理与本地 Gradio demo；训练与蒸馏为可选 extras。方法源自 Kaggle LMSYS Chatbot Arena 第四名方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 成对比较输出 A/B/tie 概率与保留内容诊断
- balanced_v2 多轮 packing：预算分配与截断显式化
- swap 双序评分平均，校正位置偏差
- 三类训练、温度标定（fit_swap_temperature）与伪标签蒸馏工具链

## 适用场景

- 为自己的偏好数据集批量打伪标签（JSONL 批处理）
- RLHF/奖励建模流程前做 LLM-as-judge 预标注
- 本地实验比较不同回答对的质量

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: `pairjudge` compares a prompt and two responses, returning **A wins / B wins / tie** probabilities, retained-content
> L24: The built-in model reference pins an exact Hub commit. Output is JSON with probabilities, verdict, model revision, 
> L93: The public example fine-tunes Apache-2.0 Qwen2.5-0.5B-Instruct on Apache-2.0 Arena human preferences, using frozen 

## 星数曲线

```mermaid
xychart-beta
    title "DaoyuanLi2816/pairjudge 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 170 --> 173
    line [171, 172, 172]
```

2026-11-26 171 → 2026-12-25 172（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6e57650f5db7` · [字段定义](../../DATASET.md)*
